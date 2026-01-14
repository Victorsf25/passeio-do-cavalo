# passeio-do-cavalo
Algoritmo do Passeio do Cavalo com visualização animada.
# ♞ O Passeio do Cavalo (Knight's Tour)

Este projeto implementa uma solução para o clássico problema do **Passeio do Cavalo** em um tabuleiro de xadrez $8 \times 8$, utilizando Python.

O objetivo é fazer o cavalo visitar todas as 64 casas do tabuleiro exatamente uma vez.

## 🚀 Tecnologias Usadas
* **Python**
* **Backtracking** (Algoritmo de força bruta inteligente)
* **Heurística de Warnsdorff** (Otimização para encontrar o caminho rapidamente)
* **Matplotlib** (Para gerar a animação do trajeto)

## 🎮 Como Executar
Este projeto foi desenvolvido para rodar no **Google Colab**, aproveitando os formulários interativos (`@param`) para escolher a posição inicial.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Victorsf25/passeio-do-cavalo/blob/main/o_passeio_do_cavalo.ipynb)

1. Clique no botão acima "Open in Colab".
2. Defina a **linha** e **coluna** inicial no menu lateral.
3. Dê o Play na célula para ver a mágica acontecer!

## 🧠 Sobre o Algoritmo
O código utiliza recursão para explorar movimentos. Para evitar que o tempo de processamento seja infinito, aplicamos a **Regra de Warnsdorff**:
> O cavalo sempre se move para a casa que tenha o *menor* número de movimentos subsequentes possíveis.

Isso evita que o cavalo entre em "becos sem saída" prematuramente.
