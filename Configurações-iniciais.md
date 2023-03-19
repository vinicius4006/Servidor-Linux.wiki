# Dependências necessárias
Antes de prosseguirmos, adicione essas dependências que irão nos auxiliar durante o caminho

> `apt install inetutils-ping net-tools iptables iptraf-ng man-db zip`

# OpenSSH Server
Vamos entrar dentro da pasta do SSH para alterar a sua porta, isso se faz para sair do padrão ou _default_.
> `sudo nano /etc/ssh/sshd_config`

> Mude a porta para 222 como na imagem, `CTRL + O - Enter - CTRL + X`, comando para salvar e sair do arquivo.

<img src="https://i.ibb.co/tLcbVL1/ssh.png" width="600">

> Agora que alteramos a porta vamos reiniciar o nosso servidor

> `/etc/init.d/ssh restart`

Para verificar se está funcionando, temos que saber o IP da máquina virtual. Coloque no terminal:

> `ifconfig -a`

Geralmente a primeira aparição do IP é nosso IP de fato, decore ou anote.

<img src="https://i.ibb.co/k5ggwbt/ip.png" width="600">

No terminal do windows:

> `ssh usuario@ip_maquina_virtual -p numero_porta`

<img src="https://i.ibb.co/RBs6nDq/ssh-senha.png" width="600">

Uma senha será pedida, digite a sua senha e veja a mágica acontecer:

<img src="https://i.ibb.co/kQyPzsV/ssh-server-2.png" width="600">

E pronto, você terá acesso remoto ao seu servidor, agora que o SSH está funcionando vamos prosseguir!

# Apache2

Agora vamos instalar o Apache2, pelo Apache2 que vai acontecer todo o gerenciamento de rota.

> `apt install apache2 apache2-doc`

Depois de instalado, ele começa o serviço automaticamente, para saber se está funcionando:

> `service apache2 status`

Se estiver tudo certo, irá aparecer algo semelhante a isso:

<img src="https://i.ibb.co/T0w4HKT/apache2.png" width="600">

Coloque o IP da máquina virtual no seu navegador, então verá uma página do Ubuntu Server se estiver tudo funcionando.

<img src="https://i.ibb.co/Z6YtBgH/web-apache2.png" width="600">

Também vamos instalar o PHP e MariaDB

> `sudo apt install php mariadb-server`

> Nas opções que ele alerta para instalar dependências, digite _Yes_ para a instalação prosseguir.

<img src="https://i.ibb.co/RPD2qr0/php-maria.png" width="600">

Para verificar se estão funcionando

> `php -version`

> `mariadb`

Se aparecer algo semelhante com a imagem abaixo, então está instalado e funcionando.

<img src="https://i.ibb.co/XL10qJd/php-mariadb-version.png" width="600">

Agora vamos configurar nosso servidor ->

















