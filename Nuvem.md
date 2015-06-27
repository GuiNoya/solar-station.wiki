## Nimbits

<p align="center"><img width="10%" height="10%" src="http://www.nimbits.com/assets/img/logohigh512.png"/></p>

[Nimbits](http://www.nimbits.com/) é um serviço de registro de dados e uma plataforma baseada em regras para conexão de pessoas, sensores e softwares à nuvem.

O [Nimbits Server](http://www.nimbits.com/download.jsp) provê uma plataforma que pode ser mantida localmente e em sistemas distribuídos. Ele processa dados e executa as regras definidas (cálculo, estatísticas, alertas, mensagens, etc) com base nas informações e, sobretudo, envia dados para a nuvem. 

O Nimbits fornece uma instância pública do servidor, a [Nimbits Public Cloud](http://cloud.nimbits.com/), na qual não é necessária a instalação do servidor localmente. Essa nuvem pública pode ser acessada com uma conta do Google ou se registrando no site.

Para auxiliar o desenvolvimento de aplicações que usem o Nimbits Server como backend, o serviço oferece uma biblioteca Java de código aberto: [Nimbits.io](http://www.nimbits.com/howto_nimbits_io.jsp).

### Configuração

O Nimbits inclui diversas ferramentas e utilidades, mas no caso, será explicado apenas o necessário. As denominações que serão usadas do Nimbits são:

* *Data point*: um ponto que irá armazenar dados (*values*), seria um sensor.
* *Access Token*: Uma chave de acesso para que aplicativos terceiros consigam utilizar a conta.
* *Folders*: Pastas que armazenam *data points*, *access tokens*, cálculos, alertas e outros, são utilizadas para organizar os itens.

<p align="center"><img width="40%" height="40%" src="main.png"/></p>

A única coisa que é necessária ser feita no servidor é a criação do access token, para tal, selecione o item da sua conta, abra o menu de contexto (botão direito) e vá em "Create Access Token".

<p align="center"><img width="40%" height="40%" src="accesstoken1.png"/></p>

Irá aparecer uma janela na qual é necessária informar o nome da chave (apenas para reconhecimento), o *token*, que será utilizado para o aplicativo realizar o acesso, o nível de permissão, que no caso será para ler/escrever em todos os pontos.

<p align="center"><img width="40%" height="40%" src="accesstoken2.png"/></p>

### Estrutura do Projeto

<!--## IBM IoT Foundation-->