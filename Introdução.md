![ubuntu_server_apache2](https://ubiq.co/tech-blog/wp-content/uploads/2020/11/how-to-set-up-apache2-virtual-hosts-on-ubuntu-730x410.jpg)

# Nosso Objetivo
Fazer com que minha máquina virtual se torne um `Servidor Web`

# Instalação do Ubuntu Server 22-04
1. Baixe a [ISO](https://ubuntu.com/download/server).
2. Instale a [máquina virutal](https://www.virtualbox.org/).
3. Ao abrir a máquina virtual clique em `novo`, e realize os procedimentos necessários, em caso de [dúvida](https://tecnoblog.net/responde/como-criar-uma-maquina-virtual-virtualbox/).
>  _No tutorial é usado linux mint como exemplo, no nosso caso é só substituir pelo ubuntu server_.

>  Antes de prosseguir com a etapa abaixo, vá em _configurações_ da máquina virtual e clique na opção _Rede_ e mude `NAT` para `Modo Bridge` e em avançado marque `Permitir Tudo`.
4. Provavelmente você estará na tela abaixo, selecione sua linguagem
<img src="https://i.ibb.co/bWFYmbC/1.png" width="600">

5. Clique em confirmar caso queira o teclado emm português, se não é só mudar.
<img src="https://i.ibb.co/Rc7QfYK/2.png" width="600">

6. Provavelmente estará marcada a opção Ubuntu Server, caso esteja na minimizada retorne para Ubuntu Server e aperte o concluído.
> O _minimized_ é versão mínima do Ubuntu Server, poderia ser o ideal para algo simples, mas alguns pacotes como o do nano, não são instalados, então pra evitar ter que instalar uma porrada de funcionalidade colocamos o completo.
<img src="https://i.ibb.co/qnN5FN1/3.png" width="600">

7. Aqui você verá sua placa de rede, não se preocupe muito com isso, apenas avance!
<img src="https://i.ibb.co/J2306tq/4.png" width="600">

8. A tela de proxy será exibida, sobre o que é proxy e como funciona, assunto para um próximo tópico, avance!
<img src="https://i.ibb.co/84wkL98/5.png" width="600">

9. Não se preocupe com essa parte, avance!
<img src="https://i.ibb.co/YfD07JN/6.png" width="600">

10. Ele mostrará a janela de particionamento, tendo a opção de usar todo o disco reservado ou particioná-lo, como reservamos 25GB não vamos querer dividir mais que isso certo? Então vamos usá-lo inteiro e avançar.
<img src="https://i.ibb.co/pz2QvJT/7.png" width="600">

11. Detalhes do particionamento, não vamos fuçar por aqui, avance.
<img src="https://i.ibb.co/8XKYZxn/8.png" width="600">

12. Uma tela como essa de certa forma assusta, mas não se preoucupe ele só diz que vai limpar esse espaço de 25GB por completo pra instalar o sistema.
<img src="https://i.ibb.co/X2CGjJg/9.png" width="600">

13. O campo por si só se explicam coloque o nome que desejar, mas não se esqueça delas!
<img src="https://i.ibb.co/8xdnm7j/10.png" width="600">

14. Não vamos colocar o Ubuntu Pro, de fato há alguns recursos interessantes, mas não vamos complicar demais, afinal haja passos a se fazer não é? Está perto de acabar!
<img src="https://i.ibb.co/9hJYSpt/11.png" width="600">

15. Marque o OpenSSH server, será um recurso que nos irá permitir acessar do nosso terminal a máquina virtual que será um servidor.
<img src="https://i.ibb.co/wsJcKh6/12.png" width="600">

16. Serviços extras que podem ser instalados, caso queira instalar algum fique á vontade, mas pularemos essa parte.
<img src="https://i.ibb.co/j6jXftx/13.png" width="600">

17. Espere a tela terminar de exibir as informações de instalação e aparecer apenas a opção de _Reboot Now_.
<img src="https://i.ibb.co/q1K1k3S/14.png" width="600">

18. Ele irá reiniciar, e uma série de linhas serão mostradas e no final deve ficar algo parecido com isso:
<img src="https://i.ibb.co/rffNxsZ/15.png" width="600">

19. Depois de logado, verá algo parecido assim:
<img src="https://i.ibb.co/8DVnwYw/16.png" width="600">

20. Agora digite `sudo apt-get upgrade` para verificar e atualizar os pacotes do sistema.

21. E pronto, nosso servidor está 100% instalado mas não está 100% funcional, agora temos que configurá-lo da maneira apropriada.










