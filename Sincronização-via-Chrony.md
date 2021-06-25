Ultima atualização em: 25/06/2021

# Sincronização de todos os Dispositivos Conectados (PC // **SolverBot** // Raspberry 4)

Para que todos os relógios estejam sincronizados e atualizados, é necessário que algum dispositivo com internet seja o servidor e os outros seus clientes. A sincronização é feita via Chrony e, até o momento, todos os dispositivos ja o tem instalado.

O arquivo alterado foi o "/etc/chrony/chrony.conf" de todos os dispositivos. Para que tudo funcione, é necessário fixar o IP da Raspberry (10.10.10.190 // ja foi feito em "etc/netplan/50...") e o IP do PC (10.10.10.191***).

restartar o chrony pra ver se ta funcionando
sudo systemctl restart chrony

Para verificar 
>> timedatectl
System clock synchronized: yes


Caso não esteja sincronizado com o server (sincronizar manualmente)

sudo ntpdate -q 10.10.10.191 (IP do servidor)



*** https://linuxconfig.org/how-to-configure-static-ip-address-on-ubuntu-18-04-bionic-beaver-linux
https://linuxize.com/post/how-to-configure-static-ip-address-on-ubuntu-20-04/