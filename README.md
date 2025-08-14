# Projeto-Pixel-Adventure
Um jogo 2D de plataforma no estilo retrô, onde o jogador explora fases, coleta moedas e enfrenta inimigos para chegar ao final de cada nível.   Este foi meu **primeiro projeto utilizando Unity**, com foco em entender conceitos básicos de desenvolvimento de jogos.
## 📖 Sobre o Projeto

O **Pixel Adventure** é um jogo casual inspirado nos clássicos dos anos 90.  
O objetivo é **desviar de obstáculos, derrotar inimigos e coletar moedas** para somar pontos até o final da fase.

Esse desenvolvimento serviu como base para consolidar meus conhecimentos iniciais em **Unity**, **C#** e **design de níveis**.

---

## 🚀 Tecnologias Utilizadas

- **Unity** (versão 2022.3 ou superior)
- **C#**
- **Aseprite** (criação de pixel art)
- **Audacity** (edição de efeitos sonoros)

---

## 📚 O que Aprendi

Durante a criação deste jogo, desenvolvi as seguintes habilidades:

1. **Movimentação de Personagem**  
   Implementação de controle responsivo usando física 2D no Unity.

2. **Detecção de Colisões**  
   Uso de `OnCollisionEnter2D` e `OnTriggerEnter2D` para interações.

3. **Sistema de Pontuação**  
   Contagem de moedas coletadas e exibição no HUD.

4. **Criação de Fases**  
   Montagem de cenários usando Tilemaps.

---

## 📂 Estrutura do Projeto

```plaintext
/
├── Assets/
│   ├── Sprites/        # Personagem, inimigos, objetos
│   ├── Scripts/        # Código em C#
│   ├── Audio/          # Trilha sonora e efeitos sonoros
│   ├── Scenes/         # Cenas do Unity (fases do jogo)
│   └── UI/             # Elementos da interface
├── ProjectSettings/    # Configurações do Unity
└── README.md           # Este documento
