# VPN

A tão famosa VPN...

<p align="center">
<img src="https://media.tenor.com/IAYe7Kips4kAAAAC/homer-simpson-vpn.gif" >
</p>

## Parecido com o IPSec

Não é algo de outro mundo, é até simples de entender, a VPN parece com a nossa IPSec que configuramos, se trata de um túnel dentro de um caminho normal de tráfego pela internet. Mas tem suas diferenças.

A principal diferença entre o **IPSec** e a **VPN** é que o **IPSec** é um protocolo de segurança usado para proteger as comunicações de rede e pode ser usado para estabelecer uma **VPN**, enquanto a **VPN** é um serviço que permite que os usuários se conectem remotamente a uma rede privada através da Internet de forma segura. A **VPN** pode ser baseada em vários protocolos, incluindo o **IPSec**, **PPTP**, **L2TP** e **SSL/TLS**, mas o **IPSec** é um dos protocolos mais populares usados para criar **VPNs** de alta segurança.

E claro que vamos tentar instalar.

## Instalação

Digite no terminal:

> `sudo wget https://git.io/vpn -O openvpn-install.sh && bash openvpn-install.sh`

> Se você digitar `ls` verá um arquivo parecido com esse:

> `openvpn-install.sh`

Agora execute:

### Mudando permissão

> `sudo chmod +x openvpn-install.sh`

* **`chmod`**: Usado para mudar as permissões de um arquivo ou diretório.
    * **`+x`**: Essa opção especifica que a permissão de execução deve ser adicionada ao arquivo "openvpn-install.sh".

Feito isso execute o arquivo:

> `sudo ./openvpn-install.sh`

### Ajustando VPN

![Parte-1](https://user-images.githubusercontent.com/28130158/236307539-70c151d9-35e4-4b8c-b788-68fe5f2a085d.gif)

* No primeiro momento estamos configurando qual **IP** o **OpenVPN** deve escutar
* No segundo momento como o IP ficará de maneira pública
* No terceiro momento ele pergunta se queremos ativar o suporte para **IPV6**
* No quarto momento ele nos pergunta qual porta queremos que o VPN escute também
* No quinto momento qual protocolo usar, **UDP** ou **TCP**
* No sexto momento sobre o DNS
* No sétimo momento se queremos usar **compression**

> ⚠️ Perceba que já está padrão, não precisamos alterar muita coisa, só clicar `ENTER`.

![parte 2 vpn](https://user-images.githubusercontent.com/28130158/236308767-d2aa550d-07a9-4f10-ada8-ade686bc3145.gif)

* No oitavo momento se queremos customizar a criptografia ou deixar padrão
* No nono momento ele nos avisa que já tem tudo que precisa e que vai instalar o **OpenVPN**

![Parte-3](https://user-images.githubusercontent.com/28130158/236308812-e55a833c-40ab-4313-96e8-994aa9adbffa.gif)

* No décimo momento ele pede o nome do nosso cliente
* no décimo primeiro momento ele nos pergunta se queremos que o arquivo de configuração no qual colocamos os parâmetros acima tenha senha.
* No décimo segundo momento ele finaliza e nos indica o caminho que está a *VPN* que configuramos `/home/vinicius/vpnrobin.ovpn`

Agora que configuramos vamos testá-lo.

### Linux

É muito mais fácil ativar no linux do que no windows um exemplo disso está aqui:

![conf vpn](https://user-images.githubusercontent.com/28130158/236313255-093a0216-9f13-4b93-8827-b8fd3de85d88.gif)

### Windows

> ✔️ Fica o desafio!!!

### Wireshark

Verificando o funcionamento:

![vpn funfando](https://user-images.githubusercontent.com/28130158/236313355-5c85b53c-e3f4-4faa-a677-6ce02e07ba49.gif)

> ⚠️  Sempre busque resolver os problemas, aqui é uma forma delas, caso não lhe satisfaça seja curioso e vá atrás.



# Webmin

<p align="center">
<img src="https://media.licdn.com/dms/image/C4E12AQFNtJ_d83W9jw/article-cover_image-shrink_423_752/0/1568826745266?e=1688601600&v=beta&t=JAOvHe8hClrtmrg4yvvIWw3TCAgaaA2AY9348W5eIxA" >
</p>

## Poderosa ferramenta

Isso mesmo que você leu, é uma poderosa ferramenta para gerenciar os nossos serviços, com ele conseguimos tornar o monitoramento mais suave e claro conseguir manipular.

## Baixando

Para baixar é preciso estar no modo `root`:

> `sudo su`

Depois de entrar no modo `root` coloque no terminal:

> `curl -o setup-repos.sh https://raw.githubusercontent.com/webmin/webmin/master/setup-repos.sh
sh setup-repos.sh`

E veja o processo acontecer.

![webmin](https://user-images.githubusercontent.com/28130158/236547043-1cb4fb81-3551-4060-9ddd-c6eac5fb4b69.gif)

## Instalando

Feito isso note que ele irá nos avisar para instalar o **Webmin**, então vamos instalá-lo:

> `sudo apt-get install webmin`

![webmin install novo](https://user-images.githubusercontent.com/28130158/236549288-ebf858ee-51f4-4953-a93a-f8ff91b824ea.gif)

## Verificando

É muito simples verificar o seu **Webmin**, basta colocar o IP da máquina virtual, no qual onde foi instalado o **Webmin** com a porta 10000 que é sua porta por padrão, no meu caso ficou assim:

> `https://192.168.2.100:10000`

![tela webmin](https://user-images.githubusercontent.com/28130158/236550045-9c80f04a-14c7-4b15-9f6a-2999cec0fe76.png)

> O usuário e senha é mesmo do seu servidor.

Entrando verá:

![servers webmin](https://user-images.githubusercontent.com/28130158/236550138-370f4d47-2755-4888-b699-5dbf08a4cbd8.png)

Isso mesmo meu jovem, você irá encontrar todos os seus serviços.

# Glossário

<p align="center">
<img src="https://www.criarmeme.com.br/meme/meme-46756-Um-dicionario-cairia-bem.jpg" >
</p>

* Kernel: O núcleo do sistema operacional Linux. É o componente principal que fornece serviços de sistema e gerencia recursos de hardware.
* Distribuição: Uma versão do Linux que inclui um kernel e um conjunto de aplicativos e utilitários de sistema. Existem várias distribuições populares, como Ubuntu, Debian, Fedora, CentOS, entre outras.
* Bash: Um shell de linha de comando padrão do Linux, usado para executar comandos e scripts.

* Terminal: Uma interface de linha de comando para interagir com o sistema operacional, digitar comandos e executar aplicativos.

* Sudo: Um comando usado para executar comandos com privilégios de superusuário (root) no Linux. Isso é necessário para realizar tarefas administrativas, como instalar pacotes de software ou modificar arquivos do sistema.

* Pacote: Um arquivo contendo um conjunto de arquivos relacionados a um determinado aplicativo ou serviço. Os pacotes são usados para instalar, atualizar ou remover software no Linux.

* Repositório: Um servidor que contém uma coleção de pacotes de software prontos para serem instalados ou atualizados em um sistema Linux.

* Serviço: Um programa ou processo em execução no sistema que fornece um determinado recurso ou funcionalidade.

* Daemon: Um serviço que é executado em segundo plano no sistema, geralmente sem interação do usuário.

* Arquivo de configuração: Um arquivo que contém parâmetros de configuração para um determinado aplicativo ou serviço.

* Diretório: Um local no sistema de arquivos usado para armazenar arquivos relacionados ou para agrupar arquivos em uma determinada hierarquia.

* Permissões de arquivo: Atributos que controlam quem pode ler, gravar e executar arquivos no sistema de arquivos do Linux.

* SSH: Protocolo de rede usado para conexões seguras e criptografadas em um terminal remoto.

* FTP: Protocolo de rede usado para transferir arquivos entre computadores em uma rede.

* Firewall: Um conjunto de regras de rede que controla o tráfego de entrada e saída em um sistema, protegendo-o contra ataques.

* LAMP: Acrônimo para Linux, Apache, MySQL e PHP, uma configuração comum de servidor web usado para executar aplicativos e serviços da web.

* RAID: Redundant Array of Independent Disks, um método de armazenamento de dados que usa múltiplos discos rígidos para aumentar a capacidade de armazenamento e melhorar a tolerância a falhas.

* Bash script: Um arquivo contendo uma série de comandos Bash que podem ser executados como um programa.

# Comandos

* ls: lista os arquivos e diretórios do diretório atual.
* cd: muda para um diretório diferente.
* pwd: exibe o diretório atual em que você está.
* mkdir: cria um novo diretório.
* touch: cria um novo arquivo vazio ou atualiza a data de modificação de um arquivo existente.
* cp: copia arquivos ou diretórios.
* mv: move arquivos ou diretórios.
* rm: exclui arquivos ou diretórios.
* cat: exibe o conteúdo de um arquivo na saída padrão.
* less: exibe o conteúdo de um arquivo de forma paginada.
* grep: pesquisa um arquivo para encontrar linhas que correspondam a um padrão específico.
* chmod: altera as permissões de acesso de um arquivo ou diretório.
* chown: altera o proprietário e/ou grupo de um arquivo ou diretório.
* ps: exibe os processos em execução no sistema.
* top: exibe os processos em execução em tempo real.
* kill: envia um sinal para um processo para encerrá-lo.
* su: muda para o usuário root ou outro usuário.
* sudo: executa um comando como o usuário root ou outro usuário com privilégios elevados.
* ifconfig: exibe informações sobre a configuração de rede.
* ping: verifica se um endereço IP está acessível.
* ssh: inicia uma sessão remota segura em um servidor.
* scp: copia arquivos entre hosts remotos de forma segura.