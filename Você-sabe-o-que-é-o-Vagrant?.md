<p> O Vagrant é uma ferramenta utilizada para construir e gerenciar ambientes de máquinas virtuais de forma mais rápida por conta do seu foco em automação. Com isso, ele aumenta a compatibilidade e flexibilidade de ambientes distintos, pois por meio do Vagrant é possível executar os mesmos serviços, em sistemas operacionais diferentes, por exemplo. </p>
<p> Ele pode ser utilizados em equipes de desenvolvimento, para que seja definido um ambiente comum para a execução dos projetos e desse modo, evitar potenciais incompatibilidades por conta da variedade de sistemas utilizados pelos desenvolvedores. Mas além de Devs, o Vagrant também pode ser usado por DevOps, Designers e para quem quer praticidade e rapidez na instalação de máquinas virtuais. </p>
<p> Além disso, essa ferramenta possui termos próprios, a seguir estão listados alguns: </p>

* Box: Refere-se a imagens que são usadas para que o Vagrant possa clonar uma VM.
* Host e Guest: o Host é o sistema operacional que está executando o Vagrant, já o Guest refere-se à máquina virtual.
* Provider: É o software responsável pela virtualização, por exemplo, o VirtualBox e Microsoft Hyper-V.
* Provisioner: Com ele é possível pré-instalar aplicações, definir configurações e ajustes de uma box, caso ela não satisfaça as suas necessidades de forma automática, através de scripts.

### Certo, mas como instalar uma VM utilizando o Vagrant?
<p> Para isso você deve executar alguns comandos no prompt, como o PowerShell, no caso do Windows, lembrando que os comandos são iguais, independente do seu SO. </p>
<p> A partir desses dois comandos, sua VM já estará funcionando! </p>

* vagrant init [nomedavm] --> Comando utilizado para iniciar um novo ambiente, o nome da VM refere-se a lista de Boxes encontradas no link: https://app.vagrantup.com/boxes/search
* vagrant up --> Comando responsável por iniciar a VM

Os comandos a seguir são utilizados caso queira ajuda, destruir ou parar a execução da VM.

* vagrant -h --> A partir dele é possível observar todos os comandos disponíveis no vagrant
* vagrant destroy --> Com isso, a execução da máquina virtual é encerrada e ela é excluída
* vagrant halt --> Comando utilizado para parar a execução da VM

# Referências bibliográficas:

[https://www.vagrantup.com/intro](https://www.vagrantup.com/intro) <br>
[https://shipit.resultadosdigitais.com.br/blog/configurando-um-ambiente-de-desenvolvimento-com-vagrant](https://shipit.resultadosdigitais.com.br/blog/configurando-um-ambiente-de-desenvolvimento-com-vagrant) <br>
[https://blog.mandic.com.br/artigos/devops-conhecendo-vagrant/](https://blog.mandic.com.br/artigos/devops-conhecendo-vagrant/) <br>
[https://learn.hashicorp.com/tutorials/vagrant/getting-started-index?in=vagrant/getting-started](https://learn.hashicorp.com/tutorials/vagrant/getting-started-index?in=vagrant/getting-started) <br>
