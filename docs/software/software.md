## Código feito usando o ArduinoIDE

## Funcionamento do Software

O firmware do **ESP32** controla o carrinho em tempo real via **Wi-Fi e protocolo MQTT**, recebendo os comandos de volante e pedais (Logitech G29) enviados pelo **Node-RED**.

### Principais Etapas

* **Comunicação e Telemetria:** Conecta-se à rede local (`projetoIntegrador`), lê o tópico `dados_volante` filtrando apenas os pacotes da equipe (`car_id = 13`) via `ArduinoJson` e envia dados de status para `carro13/status`.
* **Acionamento dos Motores (Ponte H L298N):**
  * **Tração (Motor Traseiro):** `IN1 = 21`, `IN2 = 22` e `ENA = 23` (PWM).
  * **Direção (Motor Dianteiro):** `IN3 = 25`, `IN4 = 26` e `ENB = 27` (PWM).
* **Controle Suavizado (100 Hz):** Aplica zona morta, histerese e curvas exponenciais para evitar tremidas na direção e trancos na arrancada, além de habilitar a marcha à ré pelo pedal de freio após a parada do carrinho.
* **Segurança (*Failsafe*):** Desliga os motores automaticamente se a conexão MQTT cair ou se o ESP32 ficar mais de **500 ms** sem receber comandos.
*
```cpp
#include <WiFi.h>
#include <PubSubClient.h>
#include <ArduinoJson.h>   // precisa ser a versao 7 (usa JsonDocument sem tamanho)

// ==========================================
// 1. CONFIGURACOES WI-FI E BROKER MQTT (INALTERADO)
const char* ssid = "projetoIntegrador"; //rede
const char* password = "integrador"; //senha

const char* mqtt_server = "192.168.0.101"; //rede do lab
const int mqtt_port = 1883;

const char* topicoVolante = "dados_volante";
const int CAR_ID_ESPERADO = 13;   // <<< ID da nossa equipe (igual ao escolhido no Node-RED)

// Topicos de saida (para ver no celular), montados no setup
// Ficam como carro13/status e carro13/log
String topicoStatus;
String topicoLog;

WiFiClient espClient;
PubSubClient client(espClient);

unsigned long ultimaTentativaMQTT = 0;
bool mqttEstavaConectado = false;

// ==========================================
// 2. PINOS DOS MOTORES

// TRACAO - MOTOR TRASEIRO
const int IN1 = 21;
const int IN2 = 22;
const int ENA = 23;

// DIRECAO - MOTOR DIANTEIRO
const int IN3 = 25;
const int IN4 = 26;
const int ENB = 27;

// ==========================================
// 3. PARAMETROS AJUSTAVEIS (G29)

// --- Volante ---
const float GANHO_VOLANTE = 1.0f;        // 1.0 = giro total do G29; 2.0 = esterco total com metade do giro
const float DZ_DIRECAO_LIGA = 0.04f;     // a partir daqui a direcao comeca a atuar
const float DZ_DIRECAO_DESLIGA = 0.025f; // abaixo disso a direcao solta (histerese anti-tremida)
const float EXPO_DIRECAO = 1.4f;         // >1 = mais suave perto do centro, mais forte no fim
const int PWM_DIRECAO_MIN = 120;         // menor PWM que ainda faz o motor de direcao se mexer
const int PWM_DIRECAO_MAX = 255;         // (MIN = MAX = 255 volta ao liga/desliga antigo)
const float TAU_VOLANTE_MS = 50.0f;      // suavizacao do volante (maior = mais macio e mais lento)

// --- Pedais ---
const float DZ_ACELERADOR = 0.04f;
const float DZ_FREIO = 0.04f;
const int PWM_TRACAO_MIN = 100;           // menor PWM que ainda move o carro
const int PWM_FRENTE_MAX = 168;          // nivel 4 do controle Bluetooth: map(4,0,9,100,255) = 168
const int PWM_RE_MAX = 200;              // limite da re (255 = sem limite)
const float EXPO_ACELERADOR = 1.2f;      // >1 = largada mais gentil
const float TAU_ACEL_SOBE_MS = 90.0f;    // ao pisar: largada progressiva
const float TAU_ACEL_DESCE_MS = 40.0f;   // ao soltar: resposta rapida
const float TAU_FREIO_MS = 25.0f;

// --- Re pelo pedal de freio (estilo jogo) ---
// Carro parado + pedal de freio solto + pisar no freio = re proporcional ao pedal.
// Acelerador negativo vindo do Node-RED tambem vira re.
const bool RE_PELO_FREIO = true;
const unsigned long TEMPO_PARADA_MS = 600;    // tempo sem acelerar pra considerar o carro parado
const unsigned long PAUSA_INVERSAO_MS = 120;  // pausa entre frente <-> re (protege driver e motor)

// --- Loop de controle ---
const unsigned long PASSO_CONTROLE_MS = 10;   // 100 Hz, independente da taxa de mensagens

// Parada de seguranca por falta de comando
const unsigned long TIMEOUT_COMANDO = 500; // ms
unsigned long ultimoComando = 0;
bool emTimeout = true;

// Debug no Serial (limitado para nao atrasar os comandos)
const bool DEBUG_SERIAL = true;
unsigned long ultimoPrintSerial = 0;

// Telemetria
const unsigned long INTERVALO_STATUS = 200; // ms
unsigned long ultimoStatus = 0;
float ultimoVolante = 0;      // ultimo valor recebido (bruto)
float ultimoAcelerador = 0;
float ultimoFreio = 0;
int pwmTracao = 0;    // positivo = frente, negativo = re
int pwmFreio = 0;
int pwmDirecao = 0;   // positivo = direita, negativo = esquerda
int estadoDirecao = 0; // -1 esquerda, 0 parado, 1 direita

// Estado interno do controle
float alvoVolante = 0, alvoAcelerador = 0, alvoFreio = 0;   // o que chegou do MQTT
float volanteSuave = 0, acelSuave = 0, freioSuave = 0;      // valores filtrados
bool direcaoAtiva = false;
int sentidoAtual = 0;                 // 1 frente, -1 re, 0 nenhum
unsigned long inversaoAte = 0;
unsigned long ultimoAvancoMs = 0;
unsigned long ultimoMovMs = 0;
bool reArmado = false;
unsigned long ultimoPasso = 0;

// ==========================================
// 4. LOG (Serial + MQTT) (INALTERADO)
void logMQTT(const String& msg) {
  Serial.println(msg);
  if (client.connected()) {
    client.publish(topicoLog.c_str(), msg.c_str());
  }
}

// ==========================================
// 5. FUNCOES DE MOVIMENTO (PWM 0 a 255)
void frente(int pwm) {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  analogWrite(ENA, pwm);
  pwmTracao = pwm;
  pwmFreio = 0;
}

void re(int pwm) {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  analogWrite(ENA, pwm);
  pwmTracao = -pwm;
  pwmFreio = 0;
}

// Freio ativo: IN1 e IN2 em HIGH, o PWM no ENA define a forca
void freiar(int pwm) {
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, HIGH);
  analogWrite(ENA, pwm);
  pwmTracao = 0;
  pwmFreio = pwm;
}

void pararTracao() {
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, LOW);
  analogWrite(ENA, 0);
  pwmTracao = 0;
  pwmFreio = 0;
}

void esquerda(int pwm) {
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);
  analogWrite(ENB, pwm);
}

void direita(int pwm) {
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);
  analogWrite(ENB, pwm);
}

void pararDirecao() {
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, LOW);
  analogWrite(ENB, 0);
}

void pararTudo() {
  pararTracao();
  pararDirecao();
  estadoDirecao = 0;
  pwmDirecao = 0;
  ultimoVolante = 0;
  ultimoAcelerador = 0;
  ultimoFreio = 0;
  alvoVolante = 0;
  alvoAcelerador = 0;
  alvoFreio = 0;
  volanteSuave = 0;
  acelSuave = 0;
  freioSuave = 0;
  direcaoAtiva = false;
  sentidoAtual = 0;
  inversaoAte = 0;
  reArmado = false;
  ultimoAvancoMs = millis();
  ultimoMovMs = millis();
  ultimoPasso = millis();
}

// ==========================================
// 6. CONTROLE DO CARRO

// Filtro de primeira ordem (suaviza e interpola entre mensagens).
// tauSobe vale quando o valor esta crescendo em modulo, tauDesce quando esta caindo.
float suavizar(float atual, float alvo, float dtMs, float tauSobe, float tauDesce) {
  float tau = (fabs(alvo) > fabs(atual)) ? tauSobe : tauDesce;
  return atual + (alvo - atual) * (dtMs / (tau + dtMs));
}

// Tira a zona morta e reescala o resto para 0..1 (sem sinal)
float aplicarZonaMorta(float v, float zona) {
  float a = fabs(v);
  if (a <= zona) {
    return 0.0f;
  }
  return constrain((a - zona) / (1.0f - zona), 0.0f, 1.0f);
}

// norm 0..1 -> PWM entre pwmMin e pwmMax com curva (expo)
int curvaPwm(float norm, int pwmMin, int pwmMax, float expo) {
  if (norm <= 0.0f) {
    return 0;
  }
  return (int)round(pwmMin + powf(norm, expo) * (pwmMax - pwmMin));
}

// Freio: proporcional simples (0 a 1 -> 0 a 255)
int converterParaPwm(float valorNormalizado) {
  float limitado = constrain(fabs(valorNormalizado), 0.0f, 1.0f);
  return (int)round(limitado * 255.0f);
}

// Chamado quando chega uma mensagem valida: so guarda os alvos
void receberControles(float volante, float acelerador, float freio) {
  ultimoVolante = volante;
  ultimoAcelerador = acelerador;
  ultimoFreio = freio;

  alvoVolante = constrain(volante * GANHO_VOLANTE, -1.0f, 1.0f);
  alvoAcelerador = constrain(acelerador, -1.0f, 1.0f);
  alvoFreio = constrain(freio, 0.0f, 1.0f);

  ultimoComando = millis();
  emTimeout = false;
}

// DIRECAO: proporcional ao volante, com suavizacao, curva e histerese
void atualizarDirecao(float dtMs) {
  volanteSuave = suavizar(volanteSuave, alvoVolante, dtMs, TAU_VOLANTE_MS, TAU_VOLANTE_MS);

  float av = fabs(volanteSuave);
  if (direcaoAtiva) {
    if (av < DZ_DIRECAO_DESLIGA) {
      direcaoAtiva = false;
    }
  } else if (av > DZ_DIRECAO_LIGA) {
    direcaoAtiva = true;
  }

  if (!direcaoAtiva) {
    pararDirecao();
    estadoDirecao = 0;
    pwmDirecao = 0;
    return;
  }

  float norm = aplicarZonaMorta(volanteSuave, DZ_DIRECAO_DESLIGA);
  int pwm = curvaPwm(norm, PWM_DIRECAO_MIN, PWM_DIRECAO_MAX, EXPO_DIRECAO);

  if (volanteSuave < 0.0f) {
    esquerda(pwm);
    estadoDirecao = -1;
    pwmDirecao = -pwm;
  } else {
    direita(pwm);
    estadoDirecao = 1;
    pwmDirecao = pwm;
  }
}

// TRACAO: acelerador (frente), freio e re, com pausa ao inverter o sentido
void atualizarTracao(float dtMs, unsigned long agora) {
  acelSuave = suavizar(acelSuave, alvoAcelerador, dtMs, TAU_ACEL_SOBE_MS, TAU_ACEL_DESCE_MS);
  freioSuave = suavizar(freioSuave, alvoFreio, dtMs, TAU_FREIO_MS, TAU_FREIO_MS);

  float acel = aplicarZonaMorta(acelSuave, DZ_ACELERADOR);  // 0..1
  float freio = aplicarZonaMorta(freioSuave, DZ_FREIO);     // 0..1
  bool praFrente = (acelSuave > 0.0f) && (acel > 0.0f);
  bool praTras = (acelSuave < 0.0f) && (acel > 0.0f);

  // Arma a re pelo freio: carro ja parou e o pedal de freio foi solto
  if (praFrente) {
    ultimoAvancoMs = agora;
    reArmado = false;
  } else if (freio == 0.0f && (agora - ultimoAvancoMs) > TEMPO_PARADA_MS) {
    reArmado = true;
  }

  int alvoPwm = 0; // positivo = frente, negativo = re

  if (freio > 0.0f) {
    bool reComFreio = RE_PELO_FREIO && reArmado && !praFrente && !praTras;
    if (reComFreio) {
      alvoPwm = -curvaPwm(freio, PWM_TRACAO_MIN, PWM_RE_MAX, EXPO_ACELERADOR);
    } else {
      // Freio tem prioridade sobre o acelerador
      freiar(converterParaPwm(freio));
      sentidoAtual = 0;
      return;
    }
  } else if (praFrente) {
    alvoPwm = curvaPwm(acel, PWM_TRACAO_MIN, PWM_FRENTE_MAX, EXPO_ACELERADOR);
  } else if (praTras) {
    alvoPwm = -curvaPwm(acel, PWM_TRACAO_MIN, PWM_RE_MAX, EXPO_ACELERADOR);
  }

  int sentidoDesejado = (alvoPwm > 0) - (alvoPwm < 0);

  if (sentidoDesejado == 0) {
    pararTracao();
    if (agora - ultimoMovMs > TEMPO_PARADA_MS) {
      sentidoAtual = 0;
    }
    return;
  }

  // Inversao frente <-> re: segura parado por um instante
  if (sentidoAtual != 0 && sentidoDesejado != sentidoAtual) {
    sentidoAtual = 0;
    inversaoAte = agora + PAUSA_INVERSAO_MS;
  }
  if ((long)(inversaoAte - agora) > 0) {
    pararTracao();
    return;
  }

  sentidoAtual = sentidoDesejado;
  ultimoMovMs = agora;
  if (alvoPwm > 0) {
    frente(alvoPwm);
  } else {
    re(-alvoPwm);
  }
}

// Roda a 100 Hz, mesmo entre mensagens MQTT (e isso que deixa tudo fluido)
void atualizarControle(unsigned long agora) {
  if (emTimeout) {
    return;
  }
  if (agora - ultimoPasso < PASSO_CONTROLE_MS) {
    return;
  }
  float dtMs = (float)(agora - ultimoPasso);
  if (dtMs > 50.0f) {
    dtMs = 50.0f;
  }
  ultimoPasso = agora;

  atualizarDirecao(dtMs);
  atualizarTracao(dtMs, agora);
}

// ==========================================
// 7. RECEBIMENTO E PARSE DO JSON MQTT
void callback(char* topic, byte* payload, unsigned int length) {
  if (strcmp(topic, topicoVolante) != 0) {
    return;
  }

  JsonDocument doc;
  DeserializationError erro = deserializeJson(doc, payload, length);

  if (erro) {
    static unsigned long ultimoLogErro = 0;
    if (millis() - ultimoLogErro > 1000) {
      ultimoLogErro = millis();
      logMQTT(String("Erro JSON em dados_volante: ") + erro.c_str());
    }
    return;
  }

  // Le o car_id aceitando numero (13) ou texto ("13").
  // Se o campo nao existir, assume que a mensagem e para este carro.
  int carId = CAR_ID_ESPERADO;
  JsonVariant campoId = doc["car_id"];
  if (campoId.is<int>()) {
    carId = campoId.as<int>();
  } else if (campoId.is<const char*>()) {
    carId = atoi(campoId.as<const char*>());
  } else if (campoId.is<float>()) {
    carId = (int)campoId.as<float>();
  }

  if (carId != CAR_ID_ESPERADO) {
    // Aviso a cada 2 s para ajudar a diagnosticar (ID errado no Node-RED)
    static unsigned long ultimoLogIgnorado = 0;
    if (millis() - ultimoLogIgnorado > 2000) {
      ultimoLogIgnorado = millis();
      Serial.print("Mensagem para car_id ");
      Serial.print(carId);
      Serial.print(" ignorada (o meu e ");
      Serial.print(CAR_ID_ESPERADO);
      Serial.println(")");
    }
    return;
  }

  float volante = doc["volante"] | 0.0f;
  float acelerador = doc["acelerador"] | 0.0f;
  float freio = doc["freio"] | 0.0f;

  if (DEBUG_SERIAL && millis() - ultimoPrintSerial > 250) {
    ultimoPrintSerial = millis();
    Serial.print("car_id: ");
    Serial.print(carId);
    Serial.print(" | volante: ");
    Serial.print(volante, 3);
    Serial.print(" | acelerador: ");
    Serial.print(acelerador, 3);
    Serial.print(" | freio: ");
    Serial.println(freio, 3);
  }

  receberControles(volante, acelerador, freio);
}

// ==========================================
// 8. TELEMETRIA PARA O CELULAR
float arredondar(float v) {
  return roundf(v * 1000.0f) / 1000.0f;
}

void publicarStatus() {
  if (!client.connected()) {
    return;
  }
  if (millis() - ultimoStatus < INTERVALO_STATUS) {
    return;
  }
  ultimoStatus = millis();

  JsonDocument doc;
  doc["car_id"] = CAR_ID_ESPERADO;
  doc["volante"] = arredondar(ultimoVolante);
  doc["acelerador"] = arredondar(ultimoAcelerador);
  doc["freio"] = arredondar(ultimoFreio);
  doc["direcao"] = estadoDirecao;
  doc["pwm_tracao"] = pwmTracao;
  doc["pwm_freio"] = pwmFreio;
  doc["pwm_direcao"] = pwmDirecao;
  doc["timeout"] = emTimeout;
  doc["rssi"] = WiFi.RSSI();
  doc["uptime_s"] = millis() / 1000;

  char buffer[320];
  serializeJson(doc, buffer, sizeof(buffer));
  client.publish(topicoStatus.c_str(), buffer);
}

// ==========================================
// 9. CONEXAO WI-FI E MQTT (INALTERADO)
void setup_wifi() {
  delay(10);
  Serial.println();
  Serial.print("Conectando a rede Wi-Fi: ");
  Serial.println(ssid);

  WiFi.mode(WIFI_STA);
  WiFi.setSleep(false);   // menos atraso nos comandos
  WiFi.begin(ssid, password);

  while (WiFi.status() != WL_CONNECTED) {
    delay(500);
    Serial.print(".");
  }

  espClient.setNoDelay(true);

  Serial.println("\nWi-Fi conectado com sucesso!");
  Serial.print("Endereco IP do ESP32 (carro ");
  Serial.print(CAR_ID_ESPERADO);
  Serial.print("): ");
  Serial.println(WiFi.localIP());
}

void conectarMQTT() {
  if (client.connected()) {
    return;
  }
  if (millis() - ultimaTentativaMQTT < 5000) {
    return;
  }

  ultimaTentativaMQTT = millis();
  Serial.print("Conectando ao Broker MQTT...");

  String clientId = "ESP32-Carro" + String(CAR_ID_ESPERADO) + "-";
  clientId += String(random(0xffff), HEX);

  if (client.connect(clientId.c_str())) {
    Serial.println(" Conectado!");
    client.subscribe(topicoVolante);
    logMQTT("ESP32 carro " + String(CAR_ID_ESPERADO) + " conectado | IP " +
            WiFi.localIP().toString() + " | inscrito em " + String(topicoVolante));
  } else {
    Serial.print(" Falha MQTT, codigo rc=");
    Serial.print(client.state());
    Serial.println(". Tentando novamente em 5 segundos...");
  }
}

// ==========================================
// 10. SETUP E LOOP
void setup() {
  Serial.begin(115200);

  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(ENA, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
  pinMode(ENB, OUTPUT);

  pararTudo();

  topicoStatus = "carro" + String(CAR_ID_ESPERADO) + "/status";
  topicoLog = "carro" + String(CAR_ID_ESPERADO) + "/log";

  setup_wifi();

  client.setServer(mqtt_server, mqtt_port);
  client.setCallback(callback);
  client.setBufferSize(512);

  Serial.println("Sistema iniciado!");
}

void loop() {
  if (mqttEstavaConectado && !client.connected()) {
    pararTudo();
    Serial.println("MQTT desconectado. Motores parados!");
  }
  mqttEstavaConectado = client.connected();

  if (WiFi.status() == WL_CONNECTED) {
    conectarMQTT();
    client.loop();
  }

  unsigned long agora = millis();

  // Parada de seguranca por falta de comando
  if (!emTimeout && agora - ultimoComando > TIMEOUT_COMANDO) {
    pararTudo();
    emTimeout = true;
    logMQTT("Timeout: sem comandos, motores parados");
  }

  atualizarControle(agora);
  publicarStatus();
}
``
