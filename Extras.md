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

# Comandos
