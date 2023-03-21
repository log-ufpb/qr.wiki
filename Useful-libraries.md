# Estruturas de dados úteis

### Vector:

### Priority queues 

**Usadas para armazenar um conjuto de elementos e extrair o valor máximo ou mínimo de forma eficiente.**

- Faz parte da STL de C++,  implementada como max/min heap
- Complexidade de tempo para inserção de cada elemento $O(\log n)$
- Complexidade de tempo para deleção de cada elemento $O(\log n)$
- Complexidade de tempo para buscar o elemento minímo/máximo $O(1)$
  
### Set

**Usados para armazenar elementos sem repetição de forma eficiente.**

- Faz parte da STL de C++, é implementanda como Binary Search Trees
- Complexidade de tempo para inserção de cada elemento $O(\log n)$
- Complexidade de tempo para deleção de cada elemento $O(\log n)$
- Complexidade de tempo para buscar o elemento $O(\log n)$
  
### Map

**Usados para manter elementos do tipo `<chave, valor>` sem repetição das chaves de forma eficiente (repetições de valores são possíveis).**

- Faz parte da STL de C++, é implementanda como Binary Search Trees
- Complexidade de tempo para inserção de cada elemento $O(\log n)$
- Complexidade de tempo para deleção de cada elemento $O(\log n)$
- Complexidade de tempo para buscar o elemento $O(\log n)$
  
### Disjoint Set Union

- Não faz parte da STL de C++
  
### Graphs (adjacency list)