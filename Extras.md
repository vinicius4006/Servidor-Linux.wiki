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

![parte 2 vpn](https://user-images.githubusercontent.com/28130158/236308767-d2aa550d-07a9-4f10-ada8-ade686bc3145.gif)

![Parte-3](https://user-images.githubusercontent.com/28130158/236308812-e55a833c-40ab-4313-96e8-994aa9adbffa.gif)

# Webmin

# Glossário

# Comandos
