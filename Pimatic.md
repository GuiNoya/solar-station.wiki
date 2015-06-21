O framework [Pimatic](http://www.pimatic.org/) é uma ferramenta de gerenciamento, desenvolvido com [node.js](http://nodejs.org/) para o hardware Raspberry Pi. Com ele, pode-se monitorar os sensores usados e armazenar seus dados.

O gerenciador de pacotes oficial do node.js é o [NPM](https://www.npmjs.com/) (Node Package Manager - Gerenciador de Pacotes do Node). Além de um repositório online para projetos de código aberto usando node.js, o npm ajuda na instalação de pacotes e gerenciamento de depêndencias e versão.

Ao [fazer download do node.js](https://nodejs.org/download/), já será baixado também o npm (ou ele pode ser baixado separadamente, [aqui](https://github.com/npm/npm)).

O node.js pode ser baixado e instalado diretamente pela linha de comando (no Raspbian), como apresentado [aqui](https://github.com/mysensors/Arduino/tree/master/NodeJsController):
```
sudo mkdir /opt/node       (cria diretório)
wget http://nodejs.org/dist/v0.12.4/node-v0.12.4-linux-x86.tar.gz       (download)
tar xvzf node-v0.12.4-linux-x86.tar.gz       (extrai)
sudo cp -r node-v0.12.4-linux-x86/* /opt/node       (copia conteúdo para diretório do node)
sudo nano /etc/profile       (define no path do sistema)
    NODE_JS_HOME="/opt/node"
    PATH="$PATH:$NODE_JS_HOME/bin"
    export PATH
sudo reboot       (reinicia sistema)
```

Para ver se está funcionando, pode-se executar "_node -v_", que indicará a versão do node.js instalada.
