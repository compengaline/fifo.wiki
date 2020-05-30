**Implementação**
“O sistema pode implementar essa estratégia mantendo uma fila. Os componentes dessa fila correspondem a páginas na memória. Sempre que o sistema armazena uma nova página virtual na memória, também armazena uma entrada corresponde no fim da fila. Se o sistema deve substituir uma página virtual, ele torna aquela representada pela primeira entrada da fila, removendo então a entrada. Há um trabalho maior do que aquele visto na substituição “descuidada”, mas pelo menos o método tenta prever quais páginas o processo acessará em seguida.” - Shay, Willian A. 1996. Sistemas Operacionais

A implementação do FIFO é simples e fácil. Basta manter uma fila de todas as páginas na memória. Elas são adicionadas ao final da fila quando lidas para a memória. A página que sofre *swap para o disco é sempre escolhida da frente da fila.

*swap: consiste em um tipo de cópia entre a memória principal (armazenamento primário) e o disco ( armazenamento secundário ou de apoio).

Abaixo temos o código para implementação do FIFO :

`[Código fifo](https://github.com/compengaline/fifo/blob/master/fifo.c)`