Para disponibilizar os dados na nuvem, é necessário ver o que deve ser feito.

No cenário apresentado, para que esteja tudo funcionando, não é possível obter os dados diretamente da comunicação com o arduino, devido a exclusividade da comunicação serial estabelecida com o pimatic. Então, deve-se obter os dados do pimatic, para isso, usa-se o seu banco de dados, e só então os dados são enviados ao Nimbits.

## Estrutura do Banco de Dados

O banco de dados do pimatic, versão sqlite3, pode ser dado pelo seguinte diagrama:

<p align="center"><img src="diagbd.png"/></p>

Nele, as tabelas tem as seguintes funções:
* `deviceAttribute`: guarda as informações de um atributo de cada dispositivo (ex.: Umidade do DHT11, Temperatura do DHT11, Luz do LDR).
* `attributeValueNumber`: guarda os dados de cada `deviceAttibute`, desde que o tipo seja numérico.
* `attributeValueString`: guarda os dados de cada `deviceAttribute`, desde que o tipo seja texto.
* `message`: guarda as mensagens produzidas pela pimatic.

Lembrando que o banco de dados está em sqlite3, que tem suas características, por este fato, existem tabelas iguais e alguns campo tem suas peculiaridades, como o datetime.

Para capturar as informação de um ou mais sensores, apenas as tabelas de `deviceAttribute` e `attributeValue` (Number e String), são necessárias.

A ideia é pegar o id de um sensor e um atributo, e pegar as informações na tabela `attributeValue` correspondente. Um exemplo disso é a seguinte sql:

```sql
SELECT attr.time, attr.value
FROM attributeValueNumber attr, deviceAttribute da
WHERE da.deviceId = "DHT11" AND da.attributeName = "humidity" AND attr.deviceAttributeId = da.id;
```

## Usando o banco de dados no Java

Para utilizar o sqlite em Java, é necessário ter a sua biblioteca incluída no projeto, tal dependência pode ser adicionada no `pom.xml`:

```xml
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.8.10.1</version>
</dependency>
```

Para fazer a conexão com o banco de dados, usa-se um trecho parecido com o seguinte:

```java
Connection c;
try {
    String DB_LOCATION = "/home/pi/pimatic-app/pimatic-database.sqlite";
    Class.forName("org.sqlite.JDBC");
    c = DriverManager.getConnection("jdbc:sqlite:" + DB_LOCATION);
    c.setAutoCommit(false);
} catch (ClassNotFoundException | SQLException e) {
    System.err.println(e.getClass().getName() + ": " + e.getMessage());
    System.exit(0);
}
```

O execução de comando utiliza a interface padrão em java, contendo `Statement` e executando o sql.

```java
String sql = "...";
Statement statement = c.createStatement();
statement.executeQuery(sql); // Para executar uma Query (retorna um ResultSet)
statement.executeUpdate(sql); // Executa uma atualização
statement.execute(sql); // Executa qualquer comando
```

Uma classe que realiza essas tarefas está feita [aqui](../blob/master/NimbitsClientPimatic/src/main/java/com/gg/nimbitsclientpimatic/Database.java).

## Juntando tudo

Com as informações passadas aqui e na [explicação do Nimbits](Nimbits) é possível fazer um cliente simples para sincronizar os dados do pimatic com o Nimbits. Lembrando que os dados no Nimbits são únicos, portanto se foram adicionados novamente, nada será alterado.

Apenas é necessário fazer um loop que fica sincronizando os dados, e indicar quais sensores e atributos devem ser sincronizados.

O código completo de um cliente que faz essa sincronização está disponível [aqui](../tree/master/NimbitsClientPimatic).