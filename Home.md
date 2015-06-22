# Objetivos
Monitorar remotamente a produção de energia de estações solares dispersas geograficamente, relacionando a produção de energia com fatores ambientais como umidade, temperatura, luminosidade e filtrando ruídos nos dados causados por obstruções ocasionais.

# Metas
1. Criar dispositivo para monitoramento de estação solar que contenha sensores de umidade, temperatura, luminosidade e presença.
2. Criar dispositivo que permita a retransmissão de dados coletados por estações solares próximas.
3. Criar dispositivo que colete dados transmitidos por estações solares próximas e que transmita os dados para um servidor.
4. Criar aplicação IoT para monitorar remotamente a produção de energia de estações solares dispersas geograficamente.

Observe que um mesmo dispositivo pode ser utilizado para monitor, retransmitir, coletar e apresentar os dados da estação solar.

# Componentes
## Visão geral
Os sensores usados atuam sobre plataformas de hardware aberto (Arduino, IDE 1.6.4). A comunicação sem fio foi implantada com a arquitetura aberta MySensors (1.4). A ferramenta de gerenciamento é o framework Pimatic (0.8.73), feito com o node.js (0.10.24) para o hardware Raspberry Pi (Raspbian 3.18).

## Hardware
* [Arduino Uno R3](Arduino)
* [Sensor de temperatura e umidade DHT11](DHT11)
* [Sensor de luminosidade LDR](LDR)
* [Sensor de presença HC-SR501](HC-SR501)
* [Tranceptor wireless nRF24L01+](nRF24L01 Plus)
* [Raspberry Pi 1 Modelo B](Raspberry Pi)
* [Estrutura de produtos](BOM)

## Software
* [MySensors e drivers para sensores](MySensors)
* [Pimatic e plugins](Pimatic)


# Método
* [Montagem do hardware](Montagem do Hardware)
* [Instruções para implantação do sistema](Implantação)
* [Disponibilização dos dados em nuvem](Nuvem)

<!--(ações a serem realizadas/planejamento de IoT com Nimbits e IBM IoT Foundation)-->

# Resultados
* [Codificação](Codificação)
* [Protótipo Final] (Protótipo)
* [Uso como objeto de aprendizagem](IoT)

# Conclusões