<p align="center"><img width="10%" height="10%" src="http://www.nimbits.com/assets/img/logohigh512.png"/></p>

## Definição

[Nimbits](http://www.nimbits.com/) é um serviço de registro de dados e uma plataforma baseada em regras para conexão de pessoas, sensores e softwares à nuvem.

O [Nimbits Server](http://www.nimbits.com/download.jsp) provê uma plataforma que pode ser mantida localmente e em sistemas distribuídos. Ele processa dados e executa as regras definidas (cálculo, estatísticas, alertas, mensagens, etc) com base nas informações e, principalmente, envia dados para a nuvem. 

O Nimbits fornece uma instância pública do servidor, a [Nimbits Public Cloud](http://cloud.nimbits.com/). Com ela, não é necessária a instalação do servidor localmente. Essa nuvem pública pode ser acessada com uma conta do Google ou se registrando no site.

Para auxiliar o desenvolvimento de aplicações que usem o Nimbits Server como backend, o serviço oferece uma biblioteca Java de código aberto: [Nimbits.io](http://www.nimbits.com/howto_nimbits_io.jsp).

## Configuração

O Nimbits inclui diversas ferramentas e utilidades, mas será explicado apenas o necessário. As denominações que serão usadas são:

* *Data point*: um ponto que irá armazenar dados (*values*), seria um sensor.
* *Access Token*: Uma chave de acesso para que aplicativos terceiros consigam utilizar a conta.
* *Folders*: Pastas que armazenam *data points*, *access tokens*, cálculos, alertas e outros; utilizadas para organizar os itens.

<p align="center"><img src="nimbits-main.png"/></p>

A única coisa a ser feita no servidor é a criação do *access token*. Para isso, seleciona-se o item da conta (que tem o seu email), abre-se o menu de contexto (botão direito) e vai em "Create Access Token".

Irá aparecer uma janela na qual é necessário informar o nome da chave (apenas para reconhecimento), o *token*, que será utilizado para o aplicativo realizar o acesso, e o nível de permissão, que no caso é para ler/escrever em todos os pontos.

## Estrutura do Projeto

A maneira mais fácil de utilizar o nimbits.io é com o [maven](https://maven.apache.org/). Por facilidade e comodidade, pode ser utilizada a IDE [NetBeans](https://netbeans.org/) com o plugin para maven. Para criar um novo projeto nela, deve-se selecionar uma aplicação java na pasta Maven, e então inserir as informações do projeto.

Quando o projeto for criado, adiciona-se no arquivo `pom.xml` as seguintes dependências (*tag* `dependencies`):

```xml
<dependency>
    <groupId>com.nimbits</groupId>
    <artifactId>nimbits_model</artifactId>
    <version>3.9.3-SNAPSHOT</version>
    <scope>compile</scope>
</dependency>
<dependency>
    <groupId>com.nimbits</groupId>
    <artifactId>nimbits_io</artifactId>
    <version>3.9.3-SNAPSHOT</version>
    <scope>compile</scope>
</dependency>
```

Adiciona-se também o seguinte xml ao projeto (*tag* `project`):

```xml
<parent>
    <groupId>org.sonatype.oss</groupId>
    <artifactId>oss-parent</artifactId>
    <version>7</version>
</parent>
```

O NetBeans irá então baixar os dados do repositório maven e adicioná-los ao projeto. Isso pode levar vários minutos, dependendo da velocidade da internet e do computador.

Também é possível baixar as bibliotecas em `jar`, porém são necessárias várias bibliotecas, então este método é desaconselhado.

## Principais comandos

### Autenticação

Para fazer a conexão com o servidor são necessários o endereço de email do usuário, o endereço do servidor, e a chave de acesso (*access token* configurado anteriormente), tais informação são obtidas da seguinte maneira.

```java
EmailAddress EMAIL_ADDRESS = CommonFactory.createEmailAddress("usuario@dominio.com.br");
UrlContainer INSTANCE_URL = UrlContainer.getInstance("cloud.nimbits.com");
AccessToken API_KEY = AccessToken.getInstance("chave");
```

Essas informações devem ser utilizadas para, de fato, conectar ao servidor. Para isso, o código seguinte mostra como criar uma instância de servidor (linha 1), criar o cliente para usar este servidor (linha 2), e logar na nuvem (linha 3).

```java
Server cloudServer = ServerFactory.getInstance(INSTANCE_URL, EMAIL_ADDRESS, API_KEY);
NimbitsClient client = NimbitsClientFactory.getInstance(cloudServer);
User user = client.login();
```

### Pontos

Para manipular pontos e seus dados é necessário utilizar o seu `Helper`, que pode ser obtido da seguinte forma:

```java
PointHelper pointHelper = HelperFactory.getPointHelper(cloudServer);
```

Com o `Helper`, é possível fazer algumas ações: pegar ponto (linha 1), verificar se um ponto existe (linha 2), criar ponto (linha 3), excluir ponto (linha 4), pegar o dado atual (linha 5), pegar todos os dados (linha 6), e adicionar dados (*Values*) (linha 7 e 8)

```java
Point p = pointHelper.getPoint("ponto");
pointHelper.pointExists("ponto");
pointHelper.createPoint("novo ponto", "descrição");
pointHelper.deleteEntity(p);
Value v = p.getValue();
Value vs = p.getValues();
p.setValue(value); //value é um Value
p.setValues(values); // values é um List<Value>
client.recordSeries(p);
```

### Valores

A mesma forma de manipular pontos, existe para valores, por meio de um `Helper`.

```java
ValueHelper valueHelper = HelperFactory.getValueHelper(cloudServer);
```

Com este é possível realizar operações como: gravar valor (linha 1), pegar valor atual de um ponto (linha 2), pegar todos valores de um ponto (linha 3).

```java
valueHelper.recordValues("ponto", dado); // Pode ser double ou Value
Value v = valueHelper.getValue("ponto");
List<Value> values = valueHelper.getSeries("ponto");
```

Também é possível criar valores instâncias de valores com:

```java
Value value = ValueFactory.createValueModel(valor, data);
```

Este método também aceita argumentos como `Value`, `double`, `Date` e outros.

Um cliente já implementado, mas com funcionalidade limitadas pode ser visto em [NimbitsLimitedClient.java](../blob/master/NimbitsClientPimatic/src/main/java/com/gg/nimbitsclientpimatic/NimbitsLimitedClient.java)

## Outro modo

Também é possível comunicar com o Nimbits por meio do [MQTT](http://mqtt.org/), com a carga usando o formato [JSON](http://json.org/). Para isso é necessário um cliente MQTT, como o [mosquitto](http://mosquitto.org/) ou [outros](https://github.com/mqtt/mqtt.github.io/wiki/libraries). Para registrar dados faz a conexão e envia os dados e para receber dados, registra o cliente no servidor e escuta enquanto os dados são recebidos.

Para realizar a conexão deve ser utilizado o [MQTT broker do Nimbits](http://nimbits.com/pages/server_docs/mqtt.html), conectando na URL "tcp://mqtt.nimbits.com:1883", e usando um tópico determinado por: `[id instância]/[email]/[nome ponto]/[chave]`. `id instância` é uma identificação da instância, `email` é o email de login, `nome ponto` é o nome do ponto ao que quer relacionar, e `chave` é o *token* de acesso definido na conta.

Para escutar publicações não é necessário o campo `chave`.

O conteúdo da mensagem (*Payload*) deve ter [algumas chaves](http://nimbits.com/pages/server_docs/mqtt.html), como por exemplo: "d" é o valor do ponto (numeral), "t" é o tempo em [unix time](https://pt.wikipedia.org/wiki/Era_Unix), "n" é um comentário para o valor, entre outros dados.