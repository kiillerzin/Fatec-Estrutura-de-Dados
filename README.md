# Estrutura de Dados — Fatec

Índice da série de implementações de **Estrutura de Dados em C++**, feitas do zero durante o
curso na Fatec. Cada conceito vive em seu próprio repositório, na ordem em que foi construído —
de tipos de dados e ponteiros até árvores balanceadas.

## Percurso

| # | Repositório | Conceito |
|---|---|---|
| 01 | [01-TipoDeDados](https://github.com/kiillerzin/01-TipoDeDados) | Tipos de dados, ponteiros e alocação de memória |
| 02 | [02-ArrayListaLinear](https://github.com/kiillerzin/02-ArrayListaLinear) | Lista linear sequencial sobre array |
| 03 | [03-ListaLinearComplementos](https://github.com/kiillerzin/03-ListaLinearComplementos) | Lista linear com remoção de elementos |
| 04 | [04-ListaLigada](https://github.com/kiillerzin/04-ListaLigada) | Lista ligada com alocação dinâmica |
| 05 | [05-ListaLigadaComplementos](https://github.com/kiillerzin/05-ListaLigadaComplementos) | Lista ligada com ponteiro para o último nó — inserção em tempo constante |
| 06 | [06-ListaDuplamenteLigada](https://github.com/kiillerzin/06-ListaDuplamenteLigada) | Lista duplamente ligada, travessia bidirecional |
| 07 | [07-Pilha](https://github.com/kiillerzin/07-Pilha) | Pilha (LIFO) sobre lista ligada |
| 08 | [08-Fila](https://github.com/kiillerzin/08-Fila) | Fila (FIFO) sobre lista ligada |
| 13 | [13-AVL](https://github.com/kiillerzin/13-AVL) | Árvore AVL — balanceamento por rotações |
| 13 | [13-ArvoreRemocao](https://github.com/kiillerzin/13-ArvoreRemocao) | Remoção de nós em árvore binária de busca |

## Por que separado

Um repositório por conceito mantém cada implementação legível e comparável: dá para abrir a
lista ligada ao lado da lista sequencial e ver exatamente o que muda no custo de inserção e
remoção — que é o ponto do exercício.

## Compilando

Cada repositório é autocontido e compila com qualquer compilador C++ padrão:

```bash
g++ -std=c++17 -Wall arquivo.cpp -o programa && ./programa
```

---

<sub>Parte do portfólio de <a href="https://github.com/kiillerzin">Murilo Novaes</a>.</sub>
