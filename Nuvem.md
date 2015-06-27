Para disponibilizar os dados na nuvem, é necessário ver o que deve ser feito.

No cenário apresentado, para que esteja tudo funcionando, não é possível obter os dados diretamente da comunicação com o arduino, devido a exclusividade da comunicação serial estabelecida com o pimatic. Então, deve-se obter os dados do pimatic, para isso, usa-se o seu banco de dados, e só então os dados são enviados ao Nimbits.

## Estrutura do Banco de Dados

O banco de dados do pimatic, versão sqlite3, pode ser dado pelo seguinte diagrama:

<p align="center"><img width="50%" height="50%" src="diagbd.png"/></p>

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