Deadlock são processos com estados bloqueados esperando um termino de um processo em execução.
Esta problema é muito comum em processo de serviço sincronos, banco de dados, onde um processo X só começa quando um processo Y termina.

Dependendo do tempo desse processo pode acarretar problema serios, como timeout ou sobre carga de memória.

Para resolver este problema, em alguns casos o processo pode ser reiniciado ou deve pensar em uma estratégia para evitar que um deadlock ocorra com frequẽncia.

Hoje tem se pensado muito em processos assincronos gerenciados por eventos, processos rodando com no block.
