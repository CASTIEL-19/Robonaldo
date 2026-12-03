# ⚽🤖 Robonaldo — Robô de Futebol com Arduino

## Descrição
Código em C/C++ para Arduino responsável pelo controle de movimentação do **Robonaldo**, um robô desenvolvido em equipe no 1º período da faculdade para partidas de futebol de robôs.

O sistema recebe comandos via comunicação Serial (`9600 bps`) e aciona os motores através de saídas digitais (ponte H) para realizar deslocamentos e giros em quadra.

## Comandos via Serial
Envie os caracteres abaixo pelo Monitor Serial (ou módulo Bluetooth conectado à Serial) para controlar o robô:

| Comando | Ação |
| :---: | :--- |
| `1` | Mover para frente |
| `2` | Mover para trás (ré) |
| `3` | Girar para a direita |
| `4` | Girar para a esquerda |
| `0` | Parar os motores |

## Mapeamento de Pinos (Arduino)
- **Pinos `5` e `6`:** Controle de sentido do Motor A (lado esquerdo/direito)
- **Pinos `9` e `10`:** Controle de sentido do Motor B (lado oposto)

## Tecnologias Utilizadas
- **Linguagem:** C/C++ (Arduino)
- **Plataforma:** Placa compatível com Arduino + Ponte H (controle de motores DC)
- **Comunicação:** Porta Serial (`Serial.begin(9600)`)

## Contexto Acadêmico
Primeiro projeto prático desenvolvido em equipe durante o 1º semestre da graduação em **Análise e Desenvolvimento de Sistemas**.
