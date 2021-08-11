# Conexão Matriz e Filial com OSPF. Além de conceitos de VLAN, DHCP, BGP, PPP e ACL (Em andamento)

<p> Topologia </p>

[![Topologia-Lab001.png](https://i.postimg.cc/wTv4MJz6/Topologia-Lab001.png)](https://postimg.cc/Lhc30Jh7)

<p> Para que a configuração se torne mais prática, iremos configurar em primeiro lugar as redes das extremidades, ou seja, as LANs. Visto isso, começaremos com a configuração da LAN 100, LAN-10 e a configuração do Switch-TI </p>

# VLAN 100

<p> Esta LAN será a nossa DMZ, ou seja, é uma rede em que o tráfego originário da Internet é permitido seletivamente e o tráfego originário da LAN-10 será permitido. No entanto, o tráfego originado na DMZ e destinado a LAN-10 será negado seletivamente. Explicarei o motivo mais adiante. </p>

<p> DHCP-DMZ </p>
<p> Este será o nosso servidor DHCP para a rede Filial. </p>

* IP: 192.168.0.37
* Máscara: 255.255.255.224, ou seja /27
* Gateway: 192.168.0.33

<p> HTTPS-DMZ (AAA-DMZ, irei alterar a imagem) </p>
<p> Este será o servidor HTTPS que hospedara a página da nossa empresa (não irei configurar uma página WEB, pois meu computador não suporta imagens QEMU, para que seja possível emular um SO para hospedar a página. </p>

* IP: 192.168.0.38
* Máscara: 255.255.255.224 (/27)
* Gateway: 192.168.0.33
