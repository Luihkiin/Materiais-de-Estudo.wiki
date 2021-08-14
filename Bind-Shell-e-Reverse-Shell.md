![](https://sysdig.com/wp-content/uploads/bind-shell-vs-reverse-shell-01.png)

<p> O Bind Shell é uma técnica que abre um shell de comandos em uma máquina alvo para que ela possa receber comandos vindos do computador do atacante. Isso acontece quando o atacante consegue fazer com que o usuário da máquina alvo abra um shell e fique “ouvindo” uma porta específica. Logo, o atacante se conecta ao alvo por meio desta porta e consegue executar comandos remotamente. Mas, se a máquina da vítima possuir NAT, PAT ou Firewalls bem configurados, esta técnica não será possível, pois o dispositivo não é diretamente alcançável e o tráfego será detectado e bloquedo. </p>

<p> Por conta disso surgiu o Reverse Shell, esta técnica faz com que a máquina alvo se conecte com o computador do atacante, ou seja, o atacante irá abrir uma porta para que o servidor possa conectar-se a ela. Isso reduz as chances de o Firewall detectar o tráfego malicioso e não torna o alvo vulnerável para outros ataques, pois quem escutará será a máquina do atacante. Também é possível utilizar portas populares como 80 e 443, pois elas costumam ser permitidas para o tráfego de saída e por isso, passam certas restrições do Firewall. </p>

<p> Para realizar tanto o Bind Shell, quanto o Reverse Shell, a ferramenta Netcat pode ser útil. Ela é uma ferramenta gratuita criada em 2004 e é utilizada para ler e escrever dados, transferir arquivos, testar conectividade, manutenção e realizar troubleshootings da rede, seja por CLI ou por scripts. É possível também utilizá-la em diversos sistemas operacionais, como distribuições Linux, FreeBSD, NetBSD, Windows, MacOS X e muitos outros. </p>

## Referências Bibliográficas

<p> [https://tiagosouza.com/reverse-shell-cheat-sheet-bind-shell/](https://tiagosouza.com/reverse-shell-cheat-sheet-bind-shell/) </p>
<p> [https://medium.com/@PenTest_duck/bind-vs-reverse-vs-encrypted-shells-what-should-you-use-6ead1d947aa9](https://medium.com/@PenTest_duck/bind-vs-reverse-vs-encrypted-shells-what-should-you-use-6ead1d947aa9) </p>
<p> [https://www.devmedia.com.br/netcat-o-canivete-suico-tcp-ip-revista-infra-magazine-8/26299](https://www.devmedia.com.br/netcat-o-canivete-suico-tcp-ip-revista-infra-magazine-8/26299) </p>
