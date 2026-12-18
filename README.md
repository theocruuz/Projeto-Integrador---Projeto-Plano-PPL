# Projeto-Integrador---Projeto-Plano-PPL

Projeto integrador dos alunos: Emily Beatriz, Leonardo Gil, Luis Fernando, Mayra Madalena, Thayne Estela e Théo Vítor

Nome da Equipe: Projeto Plano

Turma: Mecatrônica 3BV

Professor Técnico: Arlindo Ricarte

## Integrantes e áreas de atuação

| Leonardo | Piloto e calibração | Testes de dirigibilidade, calibração e operação |

| Luís Fernando e Beatriz | Chassi, direção, transmissão e montagem |

| Thayne | Projeto e documentação | Arquitetura, desenhos, organização da documentação |

| Théo | Eletrônica e integração elétrica | Alimentação, drivers, motores, sensores e conexões |

| Mayra | Software e controle | Comunicação, controle, sensores e automação |

# Soluções encontradas

## 1. Objetivo do projeto

Desenvolver um veículo terrestre em pequena escala para participação na Competição de Carrinhos do Projeto Integrador. O veículo deverá percorrer a pista definida pela organização, respeitando os requisitos do regulamento e utilizando a interface de controle disponibilizada.
## 2. Soluções encontradas

## 2. Soluções encontradas

- arquitetura de tração: diferencial com dois motores;
- direção: controle remoto via volante (disponibilizado pelos orientadores) e acionamento por motor DC dedicado na direção dianteira;
- controlador principal: ESP32 DevKit V1 (microcontrolador com Wi-Fi integrado);
- driver de motores: Ponte H L298N (controle de sentido e velocidade via PWM);
- câmera embarcada: smartphone (celular) acoplado ao chassi para transmissão de vídeo em tempo real (FPV);
- estratégia de alimentação: duas baterias independentes acopladas no carro (uma dedicada à potência dos motores e outra para a lógica do ESP32);
- recursos de automação, se houver: comunicação em tempo real via Wi-Fi/MQTT (Node-RED), filtragem de comandos por suavização exponencial, zonas mortas, histerese, lógica de freio/ré e failsafe de segurança (parada automática dos motores após 500 ms sem sinal).


---

## 3. Arquitetura geral

O sistema opera em malha fechada remota: os comandos de aceleração, travagem e esterçamento gerados no volante Logitech G29 são enviados via Node-RED para um broker MQTT na rede Wi-Fi (`projetoIntegrador`). O ESP32 embarcado no veículo subscreve o tópico `dados_volante`, filtra os pacotes destinados ao seu identificador e converte os valores em sinais PWM e digitais para o driver Ponte H L298N acionar os motores de tração e direção, enquanto um celular acoplado transmite a visão em primeira pessoa (FPV) para o piloto.

### Subsistemas

- **Mecânica:** Chassi de veículo RC adaptado, equipado com motor DC traseiro acoplado a diferencial mecânico para tração, mecanismo de direção dianteira acionado por motor DC dedicado e suporte estrutural para fixação das placas, baterias e celular.
- **Eletrônica:** Microcontrolador ESP32 Dev Module interligado ao driver Ponte H dupla L298N, controlando o sentido de rotação (pinos digitais `IN1` a `IN4`) e a potência/velocidade via PWM (`ENA` e `ENB`) dos dois motores DC, com malha de terra (`GND`) unificada.
- **Software:** Firmware em C++ no ESP32 com loop de controle a 100 Hz, decodificação JSON (`ArduinoJson v7`), suavização exponencial de comandos, zonas mortas, histerese, lógica de frenagem/marcha-atrás e *failsafe* de segurança (parada automática após 500 ms sem sinal).
- **Comunicação:** Conexão sem fios via Wi-Fi utilizando o protocolo MQTT (integrado ao Node-RED) para receção dos dados de telemetria e controle do volante G29 em tempo real, somada à transmissão de vídeo FPV pelo smartphone embarcado.
- **Alimentação:** Arquitetura com duas baterias independentes: uma dedicada exclusivamente ao estágio de potência dos motores (pino `VS` da L298N) e outra para alimentação da lógica de controle (`VSS` da L298N e pino `5V` do ESP32), evitando quedas de tensão e reinicializações.

---

## 4. Estado atual do desenvolvimento
Protótipo montado e funcional, com esquema elétrico de alimentação dupla validado, controle remoto operacional via Wi-Fi/MQTT pelo volante e testes de pista concluídos.

### Concluído

- [X] Definição da arquitetura geral
- [X] Projeto mecânico inicial
- [X] Diagrama elétrico inicial
- [X] Comunicação com o sistema da organização
- [X] Controle dos motores em bancada
- [X] Integração eletroeletrônica
- [X] Teste do veículo em movimento
- [X] Integração da câmera
- [ ] Outros: ____________________

### Em desenvolvimento

Treino Final
---

## 5. Planejamento

# Registro de Progresso — Projeto Integrador

**Equipe:** PPL | Emily Beatriz, Leonardo Gil, Luis Fernando, Mayra Madalena, Thayne Estela e Theo Vitor 
**Turma:** Mecatrônica 3ºAno Vespertino
**Professor técnico:** Arlindo Ricarte Primo Junior

---

# Semana 1 — 16/09/2026 a 22/09/2026

- Pesquisas bibliográficas
- Criação do repositório do Github
- Criação de um cronograma

## Concluído

# Semana 2 - 22/09/2026 a 29/09/26

- Testar a comunicação com o ESP 32
- Testar as peças
- Testar os motores

## Concluído

# Semana 3 - 30/09/2026 a 06/10/2026

- Montagem do circuito com a ponte H
- Integração da bateria
- Compra de um chassi

## Concluído

# Semana 4 07/10/2026 a 13/10/26

- Integrar o ESP 32 no carro
- Verificar o acionamento da bateria
- Fechar a carcaça do carro
- Verificar a comunicação do ESP via Bluetooth

## Concluído

# Semana 5 - 14/10/2026 a 20/10/2026

- Fazer o carro andar via Bluetooth
- Demonstrar ao nosso orientador

## Concluído

# Semana 6 - 21/10/2026 a 27/10/2026

- Otimização do carro

# Concluído

## Semana 7 - 28/10/2026 a 04/11/2026

- Integrar a carcaça do carro
- Consertar o código pra o carro andar corretamente

## Semana 8 - 05/11/2026 a 12/11/2026

- Testar novamente o carro com o código novo

# Concluído

## Semana 9 - 13/11/2026 a 20/11/2026

- Estudar o MQTT

# Concluído

## Semana 10 - 21/11/2026 a 28/11/2026

- Compilar o código MQTT no ESP 32
- Idealização da câmera

# Concluído

## Semana 11 - 29/11/2026 a 06/12/2026

- Embarque da câmera

## Semana 12 - 07/12/2026 a 14/12/2026

- Testar a comunicação com o volante
- Utilizar a comunicação da organização

# Concluído

## Semana 13 - 15/12/2026 a 18/12/2026

- Treino Final
- Competição

# Em andamento

## 6. Documentação técnica


### Documentos disponíveis

- Arquitetura geral: [mecanica.md](./docs/mecanica.md/)
- Projeto mecânico: [mecanica.md](./docs/mecanica.md/)
- Diagrama elétrico: [eletronica.md](/docs/eletronica/eletronica.md)
- Documentação do software: [software.md](/docs/software/software.md)
- Lista de materiais: [Secção 7 — Materiais e componentes](#7-materiais-e-componentes)
- Registros de testes: [testes.md](/docs/testes/testes.md)

---

## 7. Materiais e componentes

- **Microcontrolador:** ESP32 DevKit V1 (com Wi-Fi integrado).
- **Driver de motores:** Ponte H dupla L298N.
- **Atuadores:** 2 motores DC (1 motor traseiro com diferencial para tração e 1 motor dianteiro para direção).
- **Alimentação:** 2 baterias independentes (uma dedicada à potência dos motores no pino `VS` e outra para a lógica do ESP32 e `VSS`).
- **Estrutura:** Chassi de veículo RC adaptado com suportes internos.
- **Vídeo embarcado:** Telemóvel acoplado ao chassi para transmissão FPV.
- **Conexões:** Cabos jumper, conectores e placa de distribuição de terra (`GND`).

---

## 8. Comunicação com a organização

A comunicação entre o posto de pilotagem da organização e o veículo é feita via **Wi-Fi** (`projetoIntegrador`) utilizando o protocolo **MQTT** integrado ao **Node-RED**. Os comandos do volante **Logitech G29** (esterçamento, acelerador e travão) são publicados no tópico `dados_volante` e filtrados no ESP32 pelo identificador do veículo (`CAR_ID_ESPERADO = 13`), enquanto o telemóvel embarcado envia o vídeo em tempo real para o piloto.

---

## 9. Testes realizados

### Registro de Testes do Projeto

Abaixo está o cronograma de validação dos componentes e integração do sistema:

Abaixo está o cronograma de validação dos componentes eletrônicos, comunicação e integração geral do carrinho.

| Data | Teste Realizado | Resultado | Próximo Passo |
| **22/09/2026** | Teste do ESP | ✅ Deu certo, está funcionando | Teste dos Motores |
| **23/09/2026** | Teste dos Motores | ✅ Deu certo | Teste da Ponte H |
| **29/09/2026** | Teste da Ponte H | ✅ Deu certo | Teste da bateria |
| **06/10/2026** | Teste da Bateria | ✅ Deu certo | Teste do carro |
| **14/10/2026** | Teste do carro | ⚠️ Parcialmente | Novo teste do carro |
| **04/11/2026** | Novo teste do carro | ✅ Deu certo | Teste do WI-FI |
| **24/11/2026** | Teste do WI-FI no ESP | ✅ Deu certo | Teste da câmera |
| **01/12/2026** | Teste da Câmera | ✅ Deu certo | Teste do volante |
| **08/12/2026** | Teste no volante | ✅ Deu certo | Validação final do carrinho |

 
---

## 10. Registros fotográficos

<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/a1dc0321-7c43-4058-a54d-f2224c84bfbd" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/def830c4-3d08-4d8f-837c-bfc12e765bf9" />
<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/50375e53-174e-465f-91df-5c16d4aa401f" />
<img width="720" height="1280" alt="image" src="https://github.com/user-attachments/assets/c9c7180c-ac91-4ea9-84a5-deac7ac352e6" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/4871ccb1-bf4b-4e86-8d73-8ebb6035181d" />
<img width="1200" height="1600" alt="image" src="https://github.com/user-attachments/assets/97b245ad-faf7-46e2-a477-3663da3fb624" />





