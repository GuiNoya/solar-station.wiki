# Visão geral
Os sensores usados atuam sobre plataformas de hardware aberto (Arduino, IDE 1.6.4). A comunicação sem fio foi implantada com a arquitetura aberta MySensors (1.4). A ferramenta de gerenciamento é o framework Pimatic (0.8.73), feito com o node.js (0.10.24) para o hardware Raspberry Pi (Raspbian 3.18).

# Passo-a-passo Simplificado
1. Montar circuitos físicos
2. Subir códigos do MySensors para cada Arduino
3. Testar (sensores e transmissão de dados)
4. Configurar Raspberry Pi
5. Instalar Pimatic e testar
6. Configurar plugins e dispositivos no Pimatic
7. Ligar sensores e testar recebimento de dados pelo Pimatic
8. Conectar com armazenamento em nuvem
9. Implantar circuitos dos sensores na estação solar (com os repetidores necessários)
10. Rezar para tudo seguir funcionando.


## Na Estação Solar
Para colocação dos sensores no ambiente em que se encontra a placa solar, é necessário uma estrutura que os proteja contra impactos, vento e chuva, mas que não afete as leituras nem a transmissão dos sinais. Uma boa opção é.......................

## Repetidor
Pela distância entre a placa solar, onde os dados são emitidos, até onde eles são recebidos, pode ser necessário o uso de um transceptor nRF24L01+ (em um Arduino) atuando como repetidor. [Código do repetidor](https://github.com/GuiNoya/solar-station/wiki/Codifica%C3%A7%C3%A3o).

## Transmissão e Recepção
Para receber os dados vindos dos sensores (ou de um repetidor), é necessário conectar um Gateway (Arduino com código do gateway do MySensors + nRF24L01+) à Raspberry (via USB).

Para transmitir os dados lidos, é necessário conectar ao Arduino, além do sensor, também um tranceptor nRF24L01+. Os códigos do MySensors já vêm com os comandos para fazer essa transmissão.

## Plugins
Para o Pimatic, usou-se:
* [Plugin do MySensors](http://pimatic.org/plugins/pimatic-mysensors/) (hoje, em versão Beta, para servir como controlador dos sensores)
* [Plugin de informações do sistema](http://pimatic.org/plugins/pimatic-sysinfo/) (temperatura do Arduino, uso de memória, CPU)

Aos códigos originais do MySensors, adicionou-se um identificador para cada sensor (DHT 3, LDR 1, PIR 15), para o controlador gerenciá-los.