# Implementação de Árvore Rubro-Negra (Red-Black Tree) em Python

Este repositório contém uma implementação completa e "from scratch" de uma Árvore Rubro-Negra em Python. O projeto visa demonstrar o funcionamento prático das propriedades de balanceamento, rotações e recoloração.

## 🔴⚫ O que é uma Árvore Rubro-Negra?

É uma árvore binária de busca auto-balanceada onde cada nó possui um bit extra de armazenamento: a cor (Vermelho ou Preto). Essas cores são usadas para garantir que a árvore permaneça aproximadamente balanceada durante inserções e remoções.

### As 5 Propriedades Fundamentais:
1.  Todo nó é vermelho ou preto.
2.  A raiz é sempre preta.
3.  Todas as folhas (NIL) são pretas.
4.  Se um nó é vermelho, então ambos os seus filhos são pretos (não existem dois vermelhos consecutivos).
5.  Para cada nó, todos os caminhos simples dele até as folhas descendentes contêm o mesmo número de nós pretos.

## 🛠️ Funcionalidades Implementadas

* **Inserção (`insert`):** Insere um novo nó (inicialmente vermelho) e corrige violações (caso do Tio Vermelho ou Tio Preto).
* **Remoção (`delete`):** Remove nós e trata casos complexos de "duplo preto" usando o nó irmão e sobrinhos.
* **Rotações:** Rotação à Esquerda e Rotação à Direita para reestruturar a árvore.
* **Busca:** Localiza chaves na árvore.

## 🚀 Como Executar

1.  Clone o repositório:
    ```bash
    git clone [https://github.com/SEU_USUARIO/red-black-tree.git](https://github.com/SEU_USUARIO/red-black-tree.git)
    ```
2.  Execute o script principal:
    ```bash
    python estrutura_2.py
    ```

## 🎥 Demonstração

O funcionamento detalhado, mostrando as rotações e mudanças de cor em tempo real, pode ser visto no vídeo abaixo:
[https://youtu.be/GJ_f563LZrQ]
