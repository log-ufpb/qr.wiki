# Vector:

**Usados para armazenar um conjunto de elementos de forma sequencial.**

- [Faz parte da STL de C++](https://cplusplus.com/reference/vector/vector/)
- Implementação: Arrays que podem ser realocados caso ultrapassem um certo tamanho
- Complexidade de tempo das principais operações:
   - Inserção de cada elemento ao final do vector $O(1)$
   - Inserção de cada elemento no meio do vector $O(n)$
   - Remoção de cada elemento no final do vector $O(1)$
   - Remoção de cada elemento no meio do vector $O(n)$
   - Busca de um elemento pela posição $O(1)$
   - Busca de um elemento pelo valor $O(n)$

***

# Priority queues 

**Usadas para armazenar um conjunto de elementos e extrair o valor máximo ou mínimo de forma eficiente.**

- [Faz parte da STL de C++](https://cplusplus.com/reference/queue/priority_queue/)
- Implementação: Max/Min Heap
- Complexidade de tempo das principais operações:
  - Inserção de cada elemento $O(\log n)$
  - Remoção de cada elemento $O(\log n)$
  - Busca do elemento mínimo/máximo $O(1)$

***
  
# Set

**Usados para armazenar elementos sem repetição de forma eficiente.**

- [Faz parte da STL de C++](https://cplusplus.com/reference/set/set/)
- Implementação: Binary Search Trees
- Complexidade de tempo das principais operações
  - Inserção de cada elemento: $O(\log n)$
  - Remoção de cada elemento: $O(\log n)$
  - Busca de um elemento pelo valor: $O(\log n)$

***
  
# Map

**Usados para manter elementos do tipo `<chave, valor>` sem repetição das chaves de forma eficiente (repetições de valores são possíveis).**

- [Faz parte da STL de C++](https://cplusplus.com/reference/map/map/)
- Implementação: Binary Search Trees
- Complexidade de tempo das principais operações:
  - Inserção de cada elemento $O(\log n)$
  - Remoção de cada elemento $O(\log n)$
  - Busca de um elemento pela chave $O(\log n)$

***

# Disjoint Set Union

**Essa estrutura de dados armazena uma coleção de conjuntos sem sobreposição de elementos dentre eles. Ela proporciona operações eficientes para criar conjuntos, unir conjuntos e saber se dois elementos diferentes pertencem ao mesmo conjunto. Disjoint set union são usadas para implementações eficientes do algoritmo de Kruskal para Minimum Spanning Tree**

- Não faz parte da STL de C++
- Implementação: vectors ou arrays
- Complexidade de tempo das principais operações:
   - Criar um conjunto $O(1)$
   - Unir dois conjuntos $\approx O(1)$
   - Buscar o conjunto de um element $\approx O(1)$
   - Checar se dois elementos pertencem ao mesmo conjunto $\approx O(1)$
***

**Exemplo:**

<img src="https://www.techiedelight.com/wp-content/uploads/Eulerian-Cycle-in-Directed-Graph.png" align="center" width=33% height=33%>

# Graphs (adjacency list)

**Usados para representar grafos esparsos quando precisamos saber quais arcos tocam um determinado vértice. Essa estrutura de dados é eficiente em espaços de memória quando comparadas à outras implementações (e.g., matriz de adjacência). Além disso, elas podem ser mais eficientes em tempos para algoritmos como breadth-first search e depth-first search.**

- Não faz parte da STL de C++
- Implementação: vector de vector!
- Complexidade de tempo das principais operações:
   - Inserção de cada elemento ao final do vector $O(1)$
   - Remoção de cada elemento no final do vector $O(1)$
   - Buscar se existe um arco entre dois vértices $O(n)$

**Exemplo:**

<img src="https://www.techiedelight.com/wp-content/uploads/Eulerian-Cycle-in-Directed-Graph.png" align="center" width=33% height=33%>

```C++
#include<cstdio>
#include<vector>
using namespace std;

int main(){
    int total_nodes = 4;
    vector<vector<int>> graph(total_nodes); // initialise with 4 empty vectors

    graph[0].push_back(1); // adds an arc from 0 to 1
    graph[1].push_back(2); // adds an arc from 1 to 2
    graph[1].push_back(4); // adds an arc from 1 to 4
    graph[2].push_back(3); // adds an arc from 2 to 3
    graph[3].push_back(0); // adds an arc from 3 to 0
    graph[3].push_back(1); // adds an arc from 3 to 1
    graph[4].push_back(3); // adds an arc from 4 to 3


    // iterate over the arcs from each vertex
    for(int i = 0; i < total_nodes; ++i){
        for(auto j : graph[i]){
            printf("There is an arc from %d to %d\n", i, j);
        }
    }
    return 0;
}
```

***

# Graphs (adjacency matrix)

**Usados para representar grafos densos quando precisamos saber se existe um arco entre dois vértices ou o seu custo em grafos ponderados.**

- Não faz parte da STL de C++
- Implementação: array de arrays ou vector de vector, o importante é que seja uma trix $n \times n$.
- Complexidade de tempo das principais operações:
   - Inserção de um arco $O(1)$
   - Remoção de um arco $O(1)$
   - Alterar um arco $O(1)$
   - Buscar se existe um arco entre dois vértices $O(1)$
   - Buscar o custo de um arco entre dois vértices $O(1)$
   - Inserir um vértice custa a realocação da matriz para array de arrays ou a inserção do vértice em cada um dos vectors para implementação com vectors

**Exemplo:**

<img src="https://ucarecdn.com/a67cb888-aa0c-424b-8c7f-847e38dd5691/" align="center" width=33% height=33%>

```C++
#include<cstdio>
#include<vector>
using namespace std;

int main(){
    int total_nodes = 5;
    int graph_arr[total_nodes][total_nodes] = {
                                           {0, 3, 0, 7, 8},
                                           {3, 0, 1, 4, 0},
                                           {0, 1, 0, 2, 0},
                                           {7, 4, 2, 0, 3},
                                           {8, 0, 0, 3, 0}
                                          };

    // iterate over the vertices
    for(int i = 0; i < total_nodes; ++i){
       for(int j = i+1; j < total_nodes; ++j){
           if(graph_arr[i][j])
              printf("There is an edge from %d to %d with cost: %d\n", i, j, graph_arr[i][j]);
        }
    }
    printf("\n-----------------------\n\n");
    vector<vector<int>> graph_vec {
                                    {0, 3, 0, 7, 8},
                                    {3, 0, 1, 4, 0},
                                    {0, 1, 0, 2, 0},
                                    {7, 4, 2, 0, 3},
                                    {8, 0, 0, 3, 0}
                                   };

    // iterate over the vertices
    for(int i = 0; i < total_nodes; ++i){
       for(int j = i+1; j < total_nodes; ++j){
           if(graph_vec[i][j])
              printf("There is an edge from %d to %d with cost: %d\n", i, j, graph_vec[i][j]);
        }
    }
    return 0;
}
```

