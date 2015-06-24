# Visão geral
Os sensores usados atuam sobre plataformas de hardware aberto (Arduino, IDE 1.6.4). A comunicação sem fio foi implantada com a arquitetura aberta MySensors (1.4). A ferramenta de gerenciamento é o framework Pimatic (0.8.73), feito com o node.js (0.10.24) para o hardware Raspberry Pi (Raspbian 3.18).

## Na Estação Solar
Para colocação dos sensores no ambiente em que se encontra a placa solar, é necessário uma estrutura que os proteja contra impactos, vento e chuva, mas que não afete as leituras nem a transmissão dos sinais. Uma boa opção é.......................

## Repetidor
Pela distância entre a placa solar, onde os dados são emitidos, até onde eles são recebidos, pode ser necessário o uso de um transceptor nRF24L01+ (em um Arduino) atuando como repetidor. [Código do repetidor](https://github.com/GuiNoya/solar-station/wiki/Codifica%C3%A7%C3%A3o).

## Transmissão e Recepção
Para receber os dados vindos dos sensores (ou de um repetidor), é necessário conectar um Gateway (Arduino + nRF24L01+ + Código de Gateway do MySensors) à Raspberry (USB).

Para transmitir os dados, é necessário conectar no Arduino, além do sensor, um tranceptor nRF24L01+ (nos códigos do MySensors já consta a transmissão dos dados lidos).

## Plugins
Para o Pimatic, usou-se:
* [Plugin do MySensors](http://pimatic.org/plugins/pimatic-mysensors/) (hoje, em versão Beta, para servir como controlador dos sensores)
* [Plugin de informações do sistema](http://pimatic.org/plugins/pimatic-sysinfo/) (temperatura do Arduino, uso de memória, CPU)
* [Plugin de frontend](http://pimatic.org/plugins/pimatic-mobile-frontend/), para prover uma interface JQuery.

Nós códigos originais do MySensors, adicionou-se um identificador unico para cada (DHT 3, LDR 1, PIR 15), para o controlador no Pimatic gerenciá-los.