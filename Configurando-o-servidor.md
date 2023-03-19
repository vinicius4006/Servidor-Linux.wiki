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

https://i.ibb.co/k5ggwbt/ip.png





