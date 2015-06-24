## Visão geral
Os sensores usados atuam sobre plataformas de hardware aberto (Arduino, IDE 1.6.4). A comunicação sem fio foi implantada com a arquitetura aberta MySensors (1.4). A ferramenta de gerenciamento é o framework Pimatic (0.8.73), feito com o node.js (0.10.24) para o hardware Raspberry Pi (Raspbian 3.18).

## Na placa solar
Para colocação dos sensores no ambiente em que se encontra a placa solar, é necessário uma estrutura que os proteja contra impactos, vento e chuva, mas que não afete as leituras nem a transmissão dos sinais. Uma boa opção é.......................

## Repetidor
Pela distância entre a placa solar, onde os dados eram emitidos, e a Raspberry com o Gateway, onde eles eram recebidos, foi necessário o uso de um transceptor nRF24L01+ atuando como repetidor.
