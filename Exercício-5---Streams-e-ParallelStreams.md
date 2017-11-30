Este recurso vem da versão 8 para manipulação das collection. Este nova api trouxe varios operados para mapear, somar, filtra os dados de um array. Nas versões anteriores isso ocorria com fazendo vários loops.

Para usar este recurso temos duas possibilidades, o uso do stream ou parallelstream.

O que difere um do outro é:

Stream -> Usa processamento sequencial. Exemplo: Em uma lista podemos filtrar para trazer valores maior do 100 e depois realizar um transformação do campos idade de Int para String.

Neste caso a transformação só ocorre quanto a filtro for realizado.

ParallelStreams -> Como o próprio nome diz os processos podem ser executados em paralelos, pois os processos serão dividos e executados como sub tarefas administrados pelo Java (no caso quando temos processadores multi cor).