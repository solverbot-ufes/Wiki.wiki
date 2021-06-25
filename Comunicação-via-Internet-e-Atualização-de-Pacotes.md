Ultima atualização em: 25/06/2021

# Comunicação via Internet e Atualização de Pacotes

Para se comunicar via wireless com o **SolverBot** é necessário se conectar a rede WiFi **SolverBot (2.4 ou 5 GHz)** e digitar a senha **2solve2020**. A partir daí, para acessar a *Raspberry 3* dentro do robô é só digitar no terminal do computador:
> ssh ubuntu@10.10.10.10 (a senha é a mesma do WiFi)

- Ubuntu é o nome da *Rasp* e os números são referentes ao IP do roteador do **SolverBot**. A configuração do roteador do **SolverBot** está no arquivo 50-cloud-init.yaml no diretório "/etc/netplan".

A *Raspberry 4*, responsável pela aquisição dos dados da câmera, está conectada ao **SolverBot** via *Ethernet Bridge*. Para acessá-la (do PC ou do **SolverBot**), é necessário se conectar na rede WiFi do **SolverBot** e digitar:
> ssh ubuntu@10.10.10.190 (IP estático // a senha é **cloudwalker**)

Para atualizar algum pacote da *Raspberry 4*, é necessário entrar no arquivo "/etc/netplan/50-cloud-init.yaml" (quando está sendo acessada via SolverBot) e seguir as instruções que estão no arquivo. A partir daí, após reinicialização, conectar cabo ethernet na rede que deseja conectar com a Raspberry e digitar o comando:
> ssh ubuntu@xxx.xxx.x.xxx (no lugar do x será o IP atribuído pelo roteador à Raspberry // recomendo usar o app "fing" para descobrir o IP dela)
- Desta forma, a *raspberry* tem conexão com a internet e pode atualizar os seus pacotes ou fazer download de outros arquivos.
- Caso não queira conectar via SSH, ou queira reconfigurar o arquivo 50-cloud-init.yaml sem estar logado ao **SolverBot**, é só conectá-la a um monitor e a um teclado e seguir as instruções.

Para atualizar algum pacote do **SolverBot**, é necessário entrar no mesmo arquivo "50-cloud-init.yaml" e comentar tudo pertencente a *"bridges"* e retirar os comentários as seguintes linhas de *"eth1"*. **[ainda não foi testado]**
>> optional: true
>> dhcp4-overrides:
>> route-metric: 50


**OBS:** A *Raspberry 4* não tem conexão via WiFi, por isso, para que seja possível acessá-la de forma remota, é necessário que seja em *Bridge* com o **SolverBot**. Então, após fazer as atualizações necessárias, entrar no arquivo já especificado e voltar as configurações originais. Quando a *Raspberry 4* for reiniciada, ela já estará preparada para se conectar via cabo *ethernet* com o **SolverBot**. 
