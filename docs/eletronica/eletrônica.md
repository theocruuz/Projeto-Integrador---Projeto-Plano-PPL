## Diagrama Elétrico e Arquitetura do Circuito

O sistema elétrico do carrinho é dividido em duas etapas principais: **controle lógico** (realizado pelo microcontrolador **ESP32**, operando em 3,3 V) e **acionamento de potência** (realizado pelo driver **Ponte H L298N** alimentado pela fonte externa). Essa separação é necessária porque os pinos digitais do ESP32 não fornecem corrente suficiente para acionar motores DC diretamente sem risco de danos ao microcontrolador.

### Funcionamento dos Blocos

* **ESP32 (Unidade de Controle):** Responsável por processar os comandos de movimentação e enviar sinais lógicos de baixa corrente para a Ponte H através de seis pinos digitais:
  * **Sentido de rotação (`IN1`, `IN2`, `IN3` e `IN4`):** Recebem níveis lógicos altos (`HIGH` / 3,3 V) ou baixos (`LOW` / 0 V) para definir a polaridade aplicada aos terminais dos motores, permitindo girar no sentido horário (frente), anti-horário (ré) ou realizar a frenagem.
  * **Controle de velocidade (`ENA` e `ENB`):** Recebem sinais **PWM** (*Pulse Width Modulation* — Modulação por Largura de Pulso), variando o ciclo de trabalho (*duty cycle*) para controlar a tensão média entregue aos motores e, consequentemente, sua rotação.
* **Ponte H L298N (Driver de Potência):** Atua como uma chave eletrônica controlada pelos sinais do ESP32, comutando a energia da fonte externa para as saídas **OUT1/OUT2** (Motor A) e **OUT3/OUT4** (Motor B).
* **Alimentação e Referência Comum (`+12V`, `+5V` e `GND`):**
  * A fonte/bateria fornece energia ao barramento de potência da Ponte H (`+12V`) para alimentar os motores.
  * O regulador de tensão interno do módulo L298N disponibiliza uma saída estabilizada de **`+5V`**, utilizada para alimentar o ESP32 pelo pino `VIN` sem depender de cabo USB.
  * **Terra comum (`GND`):** O negativo da fonte, o `GND` da Ponte H e o `GND` do ESP32 são interligados no mesmo ponto para garantir uma referência elétrica única (0 V), condição indispensável para que o driver interprete corretamente os sinais lógicos de 3,3 V enviados pelo ESP32.

### Esquema de Ligação

<img width="2338" height="1655" alt="Schematic_Carrinho-PPL_2026-12-15" src="https://github.com/user-attachments/assets/5dc15463-d1cf-483d-acbc-734cb8437f72" />

