## Definição

O framework [Pimatic](http://www.pimatic.org/) é uma ferramenta de gerenciamento, desenvolvido com [node.js](http://nodejs.org/) para o hardware Raspberry Pi. Com ele, pode-se monitorar os sensores usados por meio de diversos plugins, e armazenar seus dados.

O gerenciador de pacotes oficial do node.js é o [NPM](https://www.npmjs.com/) (Node Package Manager - Gerenciador de Pacotes do Node). Além de um repositório online para projetos de código aberto usando node.js, o npm ajuda na instalação de pacotes e gerenciamento de depêndencias e versão.

## Instalação
Ao [fazer download do node.js](https://nodejs.org/download/), já será baixado também o npm (ou ele pode ser baixado separadamente, [aqui](https://github.com/npm/npm)).

O node.js pode ser baixado e instalado diretamente pela linha de comando (no Raspbian), como apresentado [aqui](https://github.com/mysensors/Arduino/tree/master/NodeJsController):
```
sudo mkdir /opt/node
wget http://nodejs.org/dist/v0.12.4/node-v0.12.4-linux-x86.tar.gz
tar xvzf node-v0.12.4-linux-x86.tar.gz
sudo cp -r node-v0.12.4-linux-x86/* /opt/node
sudo nano /etc/profile
    NODE_JS_HOME="/opt/node"
    PATH="$PATH:$NODE_JS_HOME/bin"
    export PATH
sudo reboot
```

Para ver se está funcionando, pode-se executar "_node -v_", que indicará a versão do node.js instalada.

Agora, depois da instalação do node.js, o Pimatic pode ser instalado (é necessário ter o [gcc](https://gcc.gnu.org/) ou algum outro compilador):
```
sudo apt-get install build-essential
cd /home/pi
mkdir pimatic-app
npm install pimatic --prefix pimatic-app --production
```

Copiando o arquivo do configuração do framework:
```
cd pimatic-app
cp ./node_modules/pimatic/config_default.json ./config.json
```

Para ver se a instalação foi bem sucedida, no diretório do Pimatic (pimatic-app) deve conter o arquivo _config.json_, e os diretórios _node_modules_ (framework e bibliotecas) e _node_modules/pimatic_ (arquivos do pimatic).

O servidor pode ser iniciado com: `sudo node_modules/pimatic/pimatic.js`

## Configuração
O arquivo de configuração do Pimatic é no formato json e inclui 4 seções básicas:
```
{
  "settings": { ... },
  "plugins": [ ... ],
  "devices": [ ... ],
  "rules": [ ... ]
}
```

Seções:
* Settings (Definições): Configuração para os servidores HTTP e HTTPS. Na configuração inicial, só o servidor HTTP está habilitado e configurado para rodar na porta 80. A senha e o nome de usuário devem estar corretos para autentificação (se esta estiver habilitada).
* Plugins (Plugins): Forma ` { "plugin": "plugin-name"` }, onde _plugin-name_ é o nome e diretório do plugin a ser incluído no framework. Todos devem ser instalados no diretório _node_modules_, com o prefixo "pimatic-". [Plugins disponíveis](http://www.pimatic.org/pages/plugins/).
* Devices (Dispositivos): Forma
```
{
  "id": "id-device",
  "class": "class-device",
  "name": "name-device",
  ...
}
```
O id deve ser único, o nome deve ser uma descrição significativa e o atributo de classe determina o plugin relacionado e o tipo de dispositivo. Para saber sobre a configuração dos dispositivos, é bom checar o plugin que será usado.
* Rules (Regras): Forma
```
{
  "id": "id-rule",
  "rule": "condição-rule"
}
```
O id deve ser único e o campo da regra é uma condição do formato "if... then..."

Outras informações sobre as seções podem ser encontradas [aqui](http://pimatic.org/pages/config/).

## Banco de Dados
O framework provê armazenamento dos dados em um banco de dados SQLite, MySQL e PostGreSQL. Por padrão, usa-se o módulo [sqlite3](https://www.npmjs.com/package/sqlite3).

Para fazer o *flush* para o banco de dados, o Pimatic usa uma configuração, o `diskSyncInterval`. Por padrão, ele faz essa operação a cada 4 horas, mas pode ser alterado em:

```
{
"settings": {
  [...]
   "database": {
     "client": "sqlite3",
     "connection": {
       "filename": "pimatic-database.sqlite"
     },
     "deleteExpiredInterval": "2h",
     "diskSyncInterval": "4h",
     [...]
 }
 [...]
}
```

O banco de dados, versão sqlite3, pode ser dado pelo seguinte diagrama:

<p align="center"><img src="diagbd.png"/></p>

Nele, as tabelas têm as seguintes funções:
* `deviceAttribute`: guarda as informações de um atributo de cada dispositivo (ex.: Umidade do DHT11, Temperatura do DHT11, Luz do LDR).
* `attributeValueNumber`: guarda os dados de cada `deviceAttibute`, se for numérico.
* `attributeValueString`: guarda os dados de cada `deviceAttribute`, se for do tipo texto.
* `message`: guarda as mensagens produzidas pelo Pimatic.

Para capturar as informação de um ou mais sensores, apenas as tabelas de `deviceAttribute` e `attributeValue` (Number e String), são necessárias. A ideia é pegar o id de um sensor e um atributo, e pegar as informações correspondentes na tabela `attributeValue`. Exemplo em SQL:

```sql
SELECT attr.time, attr.value
FROM attributeValueNumber attr, deviceAttribute da
WHERE da.deviceId = "DHT11" AND da.attributeName = "humidity" AND attr.deviceAttributeId = da.id;
```

## Acesso à Interface
Depois do framework ser iniciado, sua interface gráfica pode ser acessada em um navegador por meio do IP atribuído ao Arduíno, pela porta configurada no servidor.