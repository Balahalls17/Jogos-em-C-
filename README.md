# 🕹️ Jogos em C

![Language](https://img.shields.io/badge/Linguagem-C-00599C?style=for-the-badge&logo=c&logoColor=white)
![Status](https://img.shields.io/badge/Status-Em%20Desenvolvimento-brightgreen?style=for-the-badge)
![Terminal](https://img.shields.io/badge/Interface-Terminal%20%2F%20CLI-black?style=for-the-badge)

> *"Da lógica à criatividade: pequenos mundos construídos linha por linha no terminal."*

Bem-vindo(a) ao meu repositório de jogos desenvolvidos em **Linguagem C**! Aqui reúno projetos práticos criados para treinar lógica de programação, manipulação de matrizes, structs, vetores, ponteiros e funções de um jeito divertido e interativo.

---

## 🎮 Catálogo de Jogos

| Jogo | Gênero | Conceitos Aplicados | Status |
| :--- | :--- | :--- | :---: |
| **⚔️ Aventura Medieval** | RPG de Texto | `struct`, `matriz 2x2`, `vetores`, `ponteiros` | ✅ Concluído |
| **🔮 Oráculo / Mistério** | Investigação / Lógica | *Em breve* | 🚧 Planejado |

---

## ⚔️ Destaque: Aventura Medieval

**Aventura Medieval** é um RPG de texto onde você controla um aventureiro que precisa explorar quatro regiões de um reino para derrotar o Dragão do Castelo e conquistar o Tesouro Real antes que seus pontos de vida acabem.

<details>
<summary><b>📜 Clique aqui para ver as regras e como jogar</b></summary>
<br>

* **Status Inicial:** Você começa com **100 de Vida**, **10 moedas de Ouro**, uma **Espada** (`+5` de ataque) e um **Escudo** (`+10` de defesa).
* **O Mapa (`2x2`):**
  * 🌲 **Floresta `[0][0]`:** Esconde um baú com `+15` moedas de ouro.
  * 🦇 **Caverna `[0][1]`:** Um Goblin ataca você (seu escudo reduz o dano recebido).
  * 🏚️ **Vila Abandonada `[1][0]`:** Você encontra uma poção que recupera `+20` de vida.
  * 🏰 **Castelo `[1][1]`:** Enfrente o Dragão para conquistar o Tesouro Real e vencer!
* **Melhorias:** Use suas moedas de ouro para afiar sua espada (`+5` de bônus por melhoria).

</details>

<details>
<summary><b>🧠 Clique aqui para ver a estrutura técnica do código</b></summary>
<br>

* **`struct Item`:** Agrupa o nome e o bônus dos equipamentos do herói.
* **Vetor `bolsa[2]`:** Armazena os equipamentos na mochila do jogador.
* **Matriz `mapa[2][2]`:** Controla quais áreas já foram exploradas (`0` = livre, `1` = explorado).
* **Ponteiros (`*vida`, `*ouro`, `*venceu`):** Permitem que as funções de exploração e treino alterem diretamente o estado do personagem.

</details>

---

## 🚀 Como rodar os jogos no seu computador

1. **Clone este repositório:**
   ```bash
   git clone [https://github.com/Balahalls17/Jogos-em-C-.git](https://github.com/Balahalls17/Jogos-em-C-.git)
