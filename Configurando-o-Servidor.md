# Apache2
## Backup Inicial
Vamos fazer uma cópia do Apache2, caso alguma configuração dê muito errado e não saibamos como voltar.

> `sudo cp -r /etc/apache2 /etc/apache2-bkp`

<img src="https://i.ibb.co/ThwH8HV/cp.png" width="600"> 

Feito isso vamos prosseguir

## Alterando CHARSET
Cada região tem sua particularidade, algumas letras possuem acentos e outras não, para resolver o erro que pode surgir de colocar um acento e não aparecer vamos configurar o nosso charset no apache2. Por padrão na pasta `conf-enabled` ja está ativado, mas caso tenhamos outros sites ele estarão na pasta sites-available por exemplo, e temos que configurar para que os arquivos nessa pasta tenham o reconhecimento do nosso charset UFT-8.

> `sudo nano /etc/apache2/conf-available/charset.conf`

<img src="https://i.ibb.co/FxFk884/charset.png" width="600">

Vamos alterá-lo

<img src="https://i.ibb.co/kc4sdkY/charset-configurado.png" width="600">

Voltando para a pasta raíz `cd ~`

## Verificando os LOGS
Os logs são uma espécie de relatório, então quando acontecem erros, eles são a nossa melhor ferramenta.

> `cd /var/log/Apache2`

> access.log -> relatório de acesso

>  error.log -> relatório de erros
<img src="https://i.ibb.co/x3mYFXK/logs.png" width="600">

> `tail -f access.log` com esse comando você consegue visualizar o as últimas informações do seu relatório de acesso.

<img src="https://i.ibb.co/9qyqTYJ/accesslog.png" width="600">

> `tail -f error.log` com esse comando você consegue visualizar o as últimas informações do seu relatório de erro.

<img src="https://i.ibb.co/3kGKDm7/errorlog.png" width="600">

## Vários sites no seu servidor

Para ter vários sites por exemplo, primeiramente teremos que criar sua configuração na pasta sites-available

> `cd /etc/apache2/sites-available`

Entrando na pasta, vamos criar um exemplo copiando a configuração do site exemplo gerado pelo apache2

> `sudo cp 000-default.conf 010-site.conf`

> `sudo nano 010-site.conf`

Configure seguindo o modelo da imagem abaixo:

<img src="https://i.ibb.co/8zXVjr9/exemplo-conf-site.png" width="600">



