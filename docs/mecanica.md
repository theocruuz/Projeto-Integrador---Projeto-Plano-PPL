# Projeto Mecânico e Adaptação Estrutural

Esta seção documenta o levantamento dimensional e o processo de **adaptação (*retrofit*)** realizados sobre a plataforma mecânica do veículo.

---

## 1. Plataforma Base e *Retrofit*

Para focar o desenvolvimento na eletrônica embarcada, telemetria e controle em tempo real, o projeto partiu da estrutura física de um carrinho de controle remoto comercial:

* **Desmontagem da Eletrônica Original:** Toda a placa receptora e o circuito de controle originais de fábrica foram removidos, preservando apenas o chassi em plástico ABS, a carcaça, as rodas e os dois motores DC com suas respectivas caixas de redução.
* **Integração dos Novos Componentes:** O espaço interno do chassi foi adaptado para acomodar o microcontrolador **ESP32**, o driver **Ponte H L298N** e a bateria, mantendo o centro de gravidade baixo.
* **Suportes Superiores:** Foram adicionados pontos de fixação na parte superior da carcaça para acoplar a câmera sem obstruir o campo de visão nem interferir no esterçamento das rodas.

---

## 2. Levantamento Dimensional

As medidas abaixo foram levantadas para verificar o espaço interno disponível para a eletrônica e a folga de encaixe entre o chassi e a carenagem:

| Componente | Comprimento | Largura | Diâmetro / Observação |
| :--- | :--- | :--- | :--- |
| **Chassi (Base)** | 200,0 mm | 88,0 mm | Estrutura principal em plástico ABS |
| **Carcaça (Carenagem)** | 210,5 mm *(21,05 cm)* | 90,5 mm *(9,05 cm)* | Encaixe externo sobre o chassi |
| **Rodas** | — | — | 31,4 mm *(3,14 cm)* |

---

## 3. Sistema de Tração e Direção

* **Tração Traseira:** Motor DC original acoplado à caixa de engrenagens do eixo traseiro, responsável pela movimentação para frente e marcha à ré.
* **Direção Dianteira:** Motor DC dedicado ao mecanismo de esterçamento das rodas dianteiras, acionado proporcionalmente pelos comandos do volante via Ponte H.

---

## 4. Esquema Dimensional e Vista Lateral

Representação das vistas superior e lateral do chassi, da carcaça e dos suportes superiores adaptados:

<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/57490c35-014d-4da6-a27a-f0c3068abef9" />
