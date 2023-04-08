O DNS funciona como uma espécie de dicionário, damos o nome para o DNS e ele nos retorna o IP correspondente e vice-versa.

E como fazer isso no nosso servidor? Com **Bind9** .

## Instalando

> O Bind9 tem várias coisas legais incluindo o nosso servidor DNS

> `sudo apt-get install bind9 bind9utils bind9utils `

## Configurando
Depois de instalar vamos editar o seguinte arquivo:

> `sudo nano /etc/bind/named.conf.local`

Você verá uma imagem parecida com essa:

![named-conf-dns](https://user-images.githubusercontent.com/28130158/227806085-b94c70e6-2af4-48ea-a4e9-18a6e449bd95.png)

Desça para depois dos comentários e siga esse exemplo:

![example named conf](https://user-images.githubusercontent.com/28130158/227806342-7c040743-aad4-4562-bd71-faedfd323097.png)

No primeiro bloco nós estamos colocando o nome do site e vinculando ao nosso IP.

Agora digite `CTRL + O ENTER CTRL + X`.

Vamos colocar um DNS real para a procura no nosso servidor, para que tenha contato com o mundo afora.

> `sudo nano /etc/bind/named.conf.options`

Verá assim: 

![bind options](https://user-images.githubusercontent.com/28130158/227806635-b5226bea-be29-4b40-8a98-47006c3bf17c.png)

Retire os comentários dos `forwarders` e modifque como na figura abaixo:

![bind option confgured](https://user-images.githubusercontent.com/28130158/227806694-01297876-dd8e-4ee2-88ce-13555bb72259.png)

O mesmo procedimento de salvar e sair do aquivo.

Agora nós vamos configurar dois arquivos que vão trabalhar quando encontrarem o nome do nosso site ou o seu IP

> `sudo nano /etc/bind/db.nomedosite.com`

Siga a configuração dessa imagem e modifique quando necessário.

![db batman](https://user-images.githubusercontent.com/28130158/230734485-2972a021-7c6e-454a-896a-c2ba9f6a81d3.png)


Salve a saia do arquivo, agora digite:

> `sudo nano /etc/bind/db.ip_como_explicado_anteriormente.in-addr.arpa`

Configure conforme a imagem e modifique quando necessário.

![reverso dns batman](https://user-images.githubusercontent.com/28130158/230734618-22814ab2-e3ea-4d3c-8441-901105edf93b.png)



Salve o arquivo e saia.

## Configurações finais

Agora precisamos adicionar o IP da nossa máquina virtual para ser um DNS

> `sudo nano /etc/resolv.conf`

Configure conforme a imagem, e depois `nameserver` adicione o IP.

![nameserver](https://user-images.githubusercontent.com/28130158/227807552-4a989def-271b-4650-8cfc-9a4e8fcf589e.png)

Salve e saia do arquivo.

Vamos configurar um arquivo no qual vamos fazer uma "ligação" entre o nome do site e seu IP.

> `cd sudo nano /etc/hosts`

Modifique conforme o necessário mas aqui basta adicionar.

![hosts](https://user-images.githubusercontent.com/28130158/227807666-58120722-a153-4290-ba2d-4acc500faed4.png)

Salve e saia.

Agora vamos reiniciar o nosso servidor DNS.

> `$ sudo /etc/init.d/named restart`

![restart](https://user-images.githubusercontent.com/28130158/227807885-48bc3a09-8505-4269-b516-88c745388b4c.png)

Verifique se deu tudo certo:

> `nslookup www.seusite.com`

![nslookup certo](https://user-images.githubusercontent.com/28130158/230734331-aa8e2798-8219-4523-b904-acc39c9b8ad4.png)

Caso queria ver no navegador é preciso alterar o DNS da sua máquina para o IP que foi configurado. Depois disso você deve conseguir vê-lo.

![site_configurado](https://user-images.githubusercontent.com/28130158/230734744-f32b3c0a-291f-4339-a2ec-f618f454469c.png)





