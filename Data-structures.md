# Estruturas de dados úteis

***

### Vector:

**Usados para armazenar um conjunto de elementos de forma sequencial.**

- [Faz parte da STL de C++](https://cplusplus.com/reference/vector/vector/)
- Complexidade de tempo das principais operações:
   - Inserção de cada elemento ao final do vector $O(1)$
   - Inserção de cada elemento no meio do vector $O(n)$
   - Remoção de cada elemento no final do vector $O(1)$
   - Remoção de cada elemento no meio do vector $O(n)$
   - Buscar de um elemento $O(n)$

***

### Priority queues 

**Usadas para armazenar um conjunto de elementos e extrair o valor máximo ou mínimo de forma eficiente.**

- [Faz parte da STL de C++](https://cplusplus.com/reference/queue/priority_queue/)
- Implementação: Max/Min Heap
- Complexidade de tempo das principais operações:
  - Inserção de cada elemento $O(\log n)$
  - Remoção de cada elemento $O(\log n)$
  - Busca do elemento mínimo/máximo $O(1)$

***
  
### Set

**Usados para armazenar elementos sem repetição de forma eficiente.**

- [Faz parte da STL de C++](https://cplusplus.com/reference/set/set/)
- Implementação: Binary Search Trees
- Complexidade de tempo das principais operações
  - Inserção de cada elemento: $O(\log n)$
  - Remoção de cada elemento: $O(\log n)$
  - Busca de um elemento: $O(\log n)$

***
  
### Map

**Usados para manter elementos do tipo `<chave, valor>` sem repetição das chaves de forma eficiente (repetições de valores são possíveis).**

- [Faz parte da STL de C++](https://cplusplus.com/reference/map/map/)
- Implementação: Binary Search Trees
- Complexidade de tempo das principais operações:
  - Inserção de cada elemento $O(\log n)$
  - Remoção de cada elemento $O(\log n)$
  - Busca de um elemento $O(\log n)$

***

### Disjoint Set Union

**Usados para manter elementos do tipo `<chave, valor>` sem repetição das chaves de forma eficiente (repetições de valores são possíveis).**

- Não faz parte da STL de C++
- Implementação: 

***

### Graphs (adjacency list)

**Usados para representar grafos esparsos, pois economizam espaços em memória quando comparadas à outras implementações (e.g., matriz de adjacência)**

- Não faz parte da STL de C++
- Implementação: vector de vector
- Implementação: Arrays que podem ser realocados caso ultrapassem um certo tamanho
   - Inserção de cada elemento ao final do vector $O(1)$
   - Inserção de cada elemento no meio do vector $O(n)$
   - Remoção de cada elemento no final do vector $O(1)$
   - Remoção de cada elemento no meio do vector $O(n)$
   - Buscar de um elemento $O(n)$
