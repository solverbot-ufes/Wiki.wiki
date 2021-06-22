Ultima atualização em: 22/06/2021

# Comunicação via Internet e Atualização de Pacotes

- Para se comunicar via wireless com o **SolverBot** é necessário se conectar a rede WiFi **SolverBot (2.4 ou 5 GHz)** e digitar a senha **2solve2020**. A partir daí, para acessar a *Raspberry 3* dentro do robô é só digitar no terminal do computador (ubuntu é o nome da *Rasp* e os números são referentes ao IP do roteador do **SolverBot**):
> ssh ubuntu@10.10.10.10 (a senha é a mesma do WiFi)
- A *Raspberry 4*, responsável pela aquisição dos dados da câmera, está conectada ao **SolverBot** via *Ethernet Bridge*. Para acessá-la, é necessário se conectar na rede do **SolverBot** e digitar o IP que o roteador lhe atribuiu:
> ssh ubuntu@10.10.10.10x (no lugar do x pode ser um número de 0 a 9, geralmente, 0 ou 1. O IP ainda não é estático // a senha é **cloudwalker**)

- Para atualizar algum pacote da *Raspberry 4*, é necessário entrar no arquivo /etc/netplan/50-cloud-init.yaml (quando esta sendo acessada via SolverBot) e seguir as instruções que estão no arquivo. A partir daí, após reinicialização, conectar cabo ethernet na rede que deseja conectar com a Raspberry e digitar o comando:
> ssh ubuntu@xxx.xxx.x.xxx (no lugar do x será o IP atribuído pelo roteador à Raspberry)
> //Desta forma, a *raspberry* tem conexão com a internet e pode atualizar os seus pacotes ou fazer download de outros arquivos.
> //Caso não queira conectar via SSH, ou queira reconfigurar o arquivo 50-cloud-init.yaml sem estar logado ao **SolverBot**, é só conectar em algum monitor e um teclado.

- Para atualizar algum pacote do **SolverBot**, é necessário entrar no mesmo arquivo "50-cloud-init.yaml" e comentar tudo pertencente a *"bridges"* e retirar os comentários de *"eth1"*. **[ainda não foi testado]**

**OBS:** A *Raspberry 4* não tem conexão via WiFi, por isso, para que seja possível acessá-la de forma remota, é necessário que seja em *Bridge* com o **SolverBot**. Então, após fazer as atualizações necessárias, entrar no arquivo já especificado e voltar as configurações originais. Quando a *Raspberry 4* for reiniciada, ela já estará preparada para se conectar via cabo *ethernet* com o **SolverBot**.
