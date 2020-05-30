**O que É fifo?**

Antes de entendermos o que é FIFO veremos um a breve introdução:

**INTRODUÇÃO**

“Em um sistema multiprogramado a memória é compartilhada por um certo número de processos, isto é, as páginas lógicas desses processos são alocadas a páginas físicas até que não haja mais memória RAM disponível. A partir desse ponto, para alocar mais memória o sistema operacional deve liberar uma página física selecionando, por consequência, uma página lógica associada a essa página física. A determinação da página a ser substituída é feita por um algoritmo de substituição de páginas.” - Oliveira R. S., Carissimi A. A., Toscani S. S. - 2004 Sistemas Operacionais.

**O que é FIFO?**

A estratégia de substituição FIFO

A estratégia FIFO (First In First Out - “ primeiro que entra, primeiro que sai”) funciona da seguinte maneira: substitui a página que esteve na memória por mais tempo.

![](https://github.com/compengaline/fifo/blob/master/fifo.jpg)