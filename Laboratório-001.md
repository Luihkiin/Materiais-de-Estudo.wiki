# Conexão Matriz e Filial com OSPF. Além de conceitos de VLAN, DHCP, BGP, PPP e ACL (Em andamento)

<p> Topologia </p>

[![Topologia-Lab001.png](https://i.postimg.cc/wTv4MJz6/Topologia-Lab001.png)](https://postimg.cc/Lhc30Jh7)

<p> Para que a configuração se torne mais prática, iremos configurar em primeiro lugar as redes das extremidades, ou seja, as LANs. Visto isso, começaremos com a configuração da LAN 100, LAN-10 e a configuração do Switch-TI </p>

# VLAN 100

<p> Esta LAN será a nossa DMZ, ou seja, é uma rede em que o tráfego originário da Internet é permitido seletivamente e o tráfego originário da LAN-10 será permitido. No entanto, o tráfego originado na DMZ e destinado a LAN-10 será negado seletivamente. Explicarei o motivo mais adiante. </p>

### DHCP-DMZ
<p> Este será o nosso servidor DHCP para a rede Filial. </p>

* IP: 192.168.0.37
* Máscara: 255.255.255.224, ou seja /27
* Gateway: 192.168.0.33

### HTTPS-DMZ (AAA-DMZ, irei alterar a imagem)
<p> Este será o servidor HTTPS que hospedara a página da nossa empresa (não irei configurar uma página WEB, pois meu computador não suporta imagens QEMU, para que seja possível emular um SO para hospedar a página. </p>

* IP: 192.168.0.38
* Máscara: 255.255.255.224 (/27)
* Gateway: 192.168.0.33

### Switch-TI
<p> Primeiro vamos desativar a resolução de nomes automática, para nos poupar tempo quando errarmos alguma sintaxe. </p>

* Switch(config)# no ip domain-lookup

<p> Agora vamos configurar o hostname para identificar o dispositivo e por ser uma exigência para a configuração do SSH (O dispositivo configurado para SSH deve possuir um nome exclusivo.</p>

* Switch(config)# hostname Switch-TI

<p> Também iremos configurar um banner, coloque o texto de sua preferência, mas no meu caso foi esse abaixo:</p>

* Switch-TI(config)# banner motd # Acesso Restrito, Switch TI - Matriz #

<p> Devemos configurar senhas para aumentar a segurança (Pode utilizar a senha que quiser, apenas guarde ela para utilizar posteriormente).</p>

* Switch-TI(config)# enable secret entrar

<p> Configurar a senha da linha console </p>

* Switch-TI(config)# line console 0
* Switch-TI(config-line)# password acessolocal
* Switch-TI(config-line)# login
* Switch-TI(config-line)# exit

<p> Agora para configurar a senha do acesso remoto, devemos também configurar o SSH, criando um usuário e senha, atribuindo um domínio e criando uma chave rsa</p>

* Switch-TI(config)# username Admin password entrarssh
* Switch-TI(config)# ip domain-name empresa.com
* Switch-TI(config)# crypto key generate rsa modulus 2048 

<p> Uma observação para o comando crypto. Se você estiver criando o laboratório no Packet Tracer, realizar o comando em duas etapas: </p>

* Switch-TI(config)#crypto key generate rsa

<p> Com isso irá exibir um diálogo sobre a quantidade de bits que a chave irá ter, então digite a quantidade escolhida </p>

* Switch-TI(config)#2048

<p> Com isso, a configuração do ssh está quase concluída. Devemos apenas "ensinar" a linha vty para que ela utilize essas informações </p>

* Switch-TI(config)# line vty 0 4
* Switch-TI(config)# transport input ssh
* Switch-TI(config)# login local
* Switch-TI(config)# exit

<p> Existem outras configurações que podem ser feitas para reforçar a segurança do acesso remoto, no entanto este lab não irá contempla-las. </p>
<p> Vamos criptografar todas as senhas para obter mais segurança </p>

* Switch-TI(config)# service password-encryption	

<p> É recomendado ter o NTP configurado em seu dispositivo, para que as mensagens de log estejam com o horário correto e seja mais fácil de detectar problemas e instabilidades na rede. Para configurá-lo podemos utilizar um servidor NTP ou configurar o horário localmente, que é o que faremos nesse laboratório.</p>

<p> Exemplo: </p>

* Switch-TI# clock set [hh:mm:ss] [dia] [mês] [ano]

<p> Aplicando o comando : </p> 

* Switch-TI# clock set 17:31:00 15 Aug 2021

<p> Para visualizar o horário do seu dispositivo: </p>

* Switch-TI# show clock

<p> Agora chegou a hora de configurar as VLANs. Elas separam lógicamente as redes que estão conectadas em um switch e é uma ótima escolha para segmentar redes. </p>
<p> Iremos começar com a VLAN 100, configuraremos o nome da VLAN, a interface, o endereço e uma descrição para que seja mais fácil de identificá-la: </p>

* Switch-TI(config)# vlan 100
* Switch-TI(config-vlan)# name VLAN-DMZ-100
* Switch-TI(config-vlan)# exit

<p> Com os comandos acima, a VLAN 100 foi criada e possui um nome, agora devemos configurar um endereço para então atribui-la a uma interface. </p>

* Switch-TI(config)# int vlan 100
* Switch-TI(config-if)# description VLAN-DMZ
* Switch-TI(config-if)# ip address 192.168.0.34 255.255.255.224
* Switch-TI(config-if)# no shutdown
* Switch-TI(config-if)# exit

<p> De acordo com nossa topologia, as interfaces pertencentes a LAN 100 são e0/2 e 0/3, portanto vamos configurá-las: </p>

* Switch-TI(config)# int range e0/2-3
* Switch-TI(config-if-range)# switchport mode access
* Switch-TI(config-if-range)# switchport access vlan 100
* Switch-TI(config-if-range)# exit

<p> Pronto, as duas interfaces estão atribuídas à VLAN 100. Agora vamos configurar a VLAN 10: </p>

<p> Configurações para desenvolver (ARTIGO EM CONSTRUÇÃO): </p>

-Configurar VLANS;


	Criar a vlan 10;
	Nomeá-la;
	Sair;
	
	Entrar na interface da VLAN 10;
	Atribuir uma descrição; VLAN-INFRA; (config-if)# description
	Atribuir um IP; 192.168.0.66 255.255.255.224
	Ligar a interface; no shutdown
	Sair;


-Atribuir interfaces às VLANs;
	VLAN 10 - e0/1
-Definir o gateway padrão;
	192.168.0.33
-Configurar o trunk na e0/0
	Permitit VLANs 100 e 10
	Desativar negociação automática (DTP)
-Salvar configurações na NVRAM;
