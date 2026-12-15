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
## 2. Conceito da solução

Descrever, de forma objetiva, a solução escolhida pela equipe.

Exemplo:

- arquitetura de tração: diferencial com dois motores;
- direção: volante disponibilizado pelos orientadores.___________________;
- controlador principal: ____________________;
- driver de motores: ____________________;
- câmera embarcada: celular____________________;
- estratégia de alimentação: ____________________;
- sensores adicionais, se houver: ____________________;
- recursos de automação, se houver: ____________________.

---

## 3. Arquitetura geral



### Subsistemas

- **Mecânica:** Chassi terceirizado.
- **Eletrônica:** Circuito PWM.
- **Software:** Código integrado no ESP.
- **Comunicação:** via Wifi.
- **Alimentação:** Baterias.

---

## 4. Estado atual do desenvolvimento
Carro andando de forma independente via Bluetooth.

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

O planejamento semanal da equipe está disponível em:

[`PLANEJAMENTO.md`](PLANEJAMENTO.md)

O registro semanal de atividades está disponível em:

[`PROGRESSO.md`](PROGRESSO.md)

---

## 6. Documentação técnica

Organizar a documentação técnica, preferencialmente, nas seguintes pastas:

```text
docs/
├── arquitetura/
├── mecanica/
├── eletronica/
├── software/
└── testes/
```

### Documentos disponíveis

- Arquitetura geral: https://private-user-images.githubusercontent.com/331070846/742840108-57490c35-014d-4da6-a27a-f0c3068abef9.png?jwt=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJpc3MiOiJnaXRodWIuY29tIiwiYXVkIjoicmF3LmdpdGh1YnVzZXJjb250ZW50LmNvbSIsImtleSI6ImtleTUiLCJleHAiOjE3OTczNjE5NDIsIm5iZiI6MTc5NzM2MTY0MiwicGF0aCI6Ii8zMzEwNzA4NDYvNzQyODQwMTA4LTU3NDkwYzM1LTAxNGQtNGRhNi1hMjdhLWYwYzMwNjhhYmVmOS5wbmc_WC1BbXotQWxnb3JpdGhtPUFXUzQtSE1BQy1TSEEyNTYmWC1BbXotQ3JlZGVudGlhbD1BS0lBVkNPRFlMU0E1M1BRSzRaQSUyRjIwMjYxMjE1JTJGdXMtZWFzdC0xJTJGczMlMkZhd3M0X3JlcXVlc3QmWC1BbXotRGF0ZT0yMDI2MTIxNVQxOTA3MjJaJlgtQW16LUV4cGlyZXM9MzAwJlgtQW16LVNpZ25hdHVyZT02YWNmMDc0Nzc4ODQzMDQxNTkwZTM5OTQyNTEyNjQ0NDIxMjYxNjMzZmFiZWFlODdiMjI3NGNiZTEyNTY0OWIwJlgtQW16LVNpZ25lZEhlYWRlcnM9aG9zdCZyZXNwb25zZS1jb250ZW50LXR5cGU9aW1hZ2UlMkZwbmcifQ.11gZUTm_Qe9mDJ75qsrlexfjRHDht7veTlo6QvGM8Fg____________________
- Projeto mecânico: ____________________
- Diagrama elétrico: ____________________
- Documentação do software: ____________________
- Lista de materiais: ESP 32, Ponte H, Baterias, Chassi, Celular.____________________
- Registros de testes:____________________

---

## 7. Materiais e componentes

ESP 32
Ponte H
Baterias.
Chassi.
Celular.


---

## 8. Comunicação com a organização

Via WI-FI com um volante de console disponibilizado pela organização

## 9. Testes realizados

# Registro de Testes do Projeto

Abaixo está o cronograma de validação dos componentes eletrônicos, comunicação e integração geral do carrinho.

| Data | Teste Realizado | Resultado | Próximo Passo |
| :--- | :--- | :--- | :--- |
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

## 10. Observações

Registrar aqui informações importantes que não se encaixem nas demais seções.
