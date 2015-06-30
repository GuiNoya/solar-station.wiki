Para disponibilizar os dados na nuvem, no cenário apresentado, não é possível obter os dados diretamente da comunicação com o Arduino, devido a exclusividade da comunicação serial estabelecida com o Pimatic. Então, deve-se obter os dados do Pimatic e, para isso, usa-se o seu banco de dados, e só então os dados são enviados ao Nimbits.

## Usando o banco de dados no Java

Para utilizar o sqlite em Java, é necessário ter a sua biblioteca incluída no projeto. Tal dependência pode ser adicionada no `pom.xml`:

```xml
<dependency>
    <groupId>org.xerial</groupId>
    <artifactId>sqlite-jdbc</artifactId>
    <version>3.8.10.1</version>
</dependency>
```

Para fazer a conexão com o banco de dados do Pimatic, usa-se um código parecido com o seguinte:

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

A execução de comando utiliza a interface padrão em java, contendo `Statement` e executando uma SQL.

```java
String sql = "...";
Statement statement = c.createStatement();
statement.executeQuery(sql); // Para executar uma Query (retorna um ResultSet)
statement.executeUpdate(sql); // Executa uma atualização
statement.execute(sql); // Executa qualquer comando
```

A classe que realiza essas tarefas está [aqui](../blob/master/NimbitsClientPimatic/src/main/java/com/gg/nimbitsclientpimatic/Database.java).

## Juntando tudo

Com essas informações e do [Nimbits](Nimbits), é possível criar um cliente simples para sincronizar os dados do Pimatic com o Nimbits. Os dados no Nimbits são únicos, portanto, se foram adicionados novamente, nada será alterado.

É necessário apenas fazer um loop, que fica sincronizando os dados, e indicar quais sensores e atributos devem ser sincronizados. Deve-se atentar ao fato de que o SQLite não suporta concorrência, portanto é preciso esperar a trava de acesso ser liberada (quando o Pimatic fechar), ou fazer uma cópia do banco somente para o acesso. Também deve ser levado em consideração o intervalo de sincronia do banco de dados, apresentado na página do [Pimatic](Pimatic#banco-de-dados).

O código completo de um cliente que faz essa sincronização está em [Codificação](Codificação#nuvem).