![](https://s.profissionaisti.com.br/wp-content/uploads/2020/12/nmap-seguranca-software.jpg)

<p> O Network Mapper, mais conhecido como Nmap, foi criado por Gordon “Fyodor” Lyon em 1997. Ele é um Port Scanner gratuito e de código aberto (open source) utilizado para a auditoria de segurança e exploração de rede, seja para fins maliciosos, como descobrir serviços vulneráveis habilitados na rede para depois explorá-los ou para fins éticos, como descobrir o inventário de rede da sua empresa, gerenciar o escalonamento de upgrade de serviços e monitorar hosts. </p>
<p> Por mais que seja antigo, o Nmap está entre os melhores utilitários para realizar o mapeamento de portas e descobrimento de redes, além de ser possível utilizá-lo no Windows, MacOS e distribuições Linux. Por isso, é utilizado tanto por Administradores de Sistemas, quanto por DevOps e Engenheiros de Redes. </p>
<p> O Nmap funciona através da realização de um Three-Way-Handshake do protocolo TCP/IP em cada porta. E a partir da resposta obtida, é possível saber se determinada porta está aberta ou não. Para realizar tal tarefa, o Nmap conta com mais de 100 opções de comandos, o que pode confundir pessoas que começaram a utilizá-lo em pouco tempo. </P>
<p> Agora que sabemos o que é esta poderosa ferramenta, mostrarei alguns comandos. A sintaxe de grande parte dos comandos do Nmap segue este padrão: </p> 
 
* nmap [Tipo de Scan] [Opções] {Especificações do Alvo} 

**Alvo** é o endereço IP ou nome do host ou o IP da rede que deseja-se escanear. <br>
**Tipo** de Scan varia de acordo com a necessidade. <br>

<p> Comandos mais comuns: </p>

* nmap [alvo] --> Realiza um scan em diversas portas da pilha TCP/IP
* nmap -sV [alvo] --> Com este comando você pode detectar os serviços que estão sendo executados no alvo.
* nmap -A [alvo] --> o parâmetro -A habilita o modo agressivo, o que permite a detecção de S.O. e versão de serviços.
* nmap -sP [alvo] --> A partir dele você consegue encontrar os hosts ativos em uma rede
* nmap -p[número da porta] [alvo] --> Utilizado para escanear uma porta específica em um alvo. Pode também escanear uma faixa de portas com uma simples modificação: <br>
nmap -p[porta inicial]-[porta final] <alvo> <br>
E outra para todas as portas: <br>
nmap -p- [alvo] <br>

<p> Por fim, para obter ajuda sobre o funcionamento dos comandos: </p>

* nmap -h

# Referências bibliográficas

[https://nmap.org/book/preface.html#preface-intro](https://nmap.org/book/preface.html#preface-intro) <br>
[http://docente.ifrn.edu.br/josemacedo/disciplinas/2019/2019.1/praticas-de-laboratorio/01-portscan-com-nmap](http://docente.ifrn.edu.br/josemacedo/disciplinas/2019/2019.1/praticas-de-laboratorio/01-portscan-com-nmap) <br>
[http://www.bosontreinamentos.com.br/seguranca/12-exemplos-de-uso-do-utilitario-nmap/](http://www.bosontreinamentos.com.br/seguranca/12-exemplos-de-uso-do-utilitario-nmap/) <br>
[https://www.softwaretestinghelp.com/port-scanners/#3_NMap](https://www.softwaretestinghelp.com/port-scanners/#3_NMap) <br>