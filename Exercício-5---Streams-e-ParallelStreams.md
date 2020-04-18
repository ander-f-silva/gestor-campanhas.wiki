Este recurso na versão 8 do Java para manipulação das collection. Esta nova api trouxe vários operadores para mapear, somar, filtra os dados de um array. Nas versões anteriores isso ocorria utilizando vários loops.

Para usar estes recursos temos duas possibilidades através das classes Stream e/ou Parallel Stream.

O que difere um do outro é:

* Stream -> Usa processamento sequencial. Exemplo: Em uma lista podemos filtrar para trazer valores maior do 100 e depois realizar um transformação do campos idade de Int para String.

Neste caso a transformação só ocorre quanto a filtro for realizado.

* ParallelStreams -> Como o próprio nome diz os processos podem ser executados em paralelos, pois os processos serão dividos e executados como sub tarefas administrados pelo Java (no caso quando temos processadores multi cor).