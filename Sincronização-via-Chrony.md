Ultima atualização em: 28/06/2021

# Sincronização de todos os dispositivos conectados (PC // **SolverBot** // Raspberry 4)

A sincronização é feita via Chrony, uma implementação versátil do Network Time Protocol (NTP) que pode sincronizar o relógio do sistema com servidores NTP, relógios de referência. Então, para que todos os clocks estejam sincronizados e atualizados, é necessário que algum dispositivo com internet seja o servidor e os outros seus clientes.

Para tal, é preciso instalar o chrony em todos os dispositivos e editar o arquivo "/etc/chrony/chrony.conf".

No servidor, a seguinte linha tem que ser adicionada depois de "makestep 1 3":
> allow 10.10.10.0/24 (Endereços dados pelo roteador do SolverBot. O IP do servidor é 10.10.10.191)

Nos clientes, duas linhas precisam ser adicionadas. Uma depois de "pool 2.ubuntu.pool.ntp.org iburst maxsources 2":
> pool 10.10.10.191 iburst (com o IP do servidor)

e outra depois de "makestep 1 3":
> server 10.10.10.191

Para que tudo funcione, é necessário fixar o IP de todos os dispostivos. O da Raspberry (10.10.10.190 // ja foi feito em "etc/netplan/50...") e o IP do PC (10.10.10.191). O IP do SolverBot é sempre 10.10.10.10 .

Após essa configuração, reinicie o chrony:
> sudo systemctl restart chrony

E verifique se os clientes estão sincronizados com o comando:
> timedatectl

Se no resultado diz "System clock synchronized: yes", então, aquele cliente está sincronizado com o server.

Caso não esteja sincronizado com o server, tente sincronizar manualmente:

> sudo ntpdate -q 10.10.10.191 (IP do servidor)

Repita o processo do timedatectl para verificar se está sincronizado.

Caso haja dúvida para transformar o IP em IP estático, [esse exemplo](https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux) foi usado para o ubuntu server e [esse exemplo](https://linuxize.com/post/how-to-configure-static-ip-address-on-ubuntu-20-04/) para o ubuntu desktop.
