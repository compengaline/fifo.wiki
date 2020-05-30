**Vantagens:**

A vantagem principal é sua simplicidade. O sistema operacional faz o reescalonamento apenas quando é absolutamente necessário. A sobrecarga estão é pequena.

**Desvantagens:**

“FIFO peca por desconsiderar a utilização de uma página, ou seja, a página apontada como primeira da fila pode ser uma página acessada muito frequentemente ou que será necessária em breve. Substituí-la provocará uma falta de página, ou seja, a escolha da página lógica vítima foi inadequada.” Oliveira R. S. 2004. Sistemas Operacionais

Pelo fato de existirem processos grandes que podem ter entrado primeiro na fila e processos pequenos que podem entrar após esses processos maiores, o tempo de resposta nem sempre é satisfatório pois os processos grandes serão atendidos primeiro conforme a fila. Logo os processos menores terão tempo de espera maior.

 