# Objetivos
Monitorar remotamente a produção de energia de estações solares dispersas geograficamente, relacionando a produção de energia com fatores ambientais como umidade, temperatura, luminosidade e filtrando ruídos nos dados causados por obstruções ocasionais.

# Metas
1. Criar dispositivo para monitoramento de estação solar que contenha sensores de umidade, temperatura, luminosidade e presença.
2. Criar dispositivo que permita a retransmissão de dados coletados por estações solares próximas.
3. Criar dispositivo que colete dados transmitidos por estações solares próximas e que transmita os dados para um servidor.
4. Criar aplicação IoT para monitorar remotamente a produção de energia de estações solares dispersas geograficamente.

Observe que um mesmo dispositivo pode ser utilizado para monitor, retransmitir, coletar e apresentar os dados da estação solar.

# Componentes
## Hardware
* [Arduino Uno R3](Arduino)
* [Sensor de temperatura e umidade DHT11](DHT11)
* [Sensor de luminosidade LDR](LDR)
* [Sensor de presença HC-SR501](HC-SR501)
* [Transmissor/receptor wireless nRF24L01+](nRF24L01+)
* [Raspberry Pi 1 Modelo B](Raspberry Pi)
* Jumpers (cabos)

## Software
* [MySensors e drivers para sensores](MySensors)
* [Pimatic e plugins](Pimatic)


# Método
* [Instruções para montagem do hardware](Montagem do Hardware)
* [Instruções para implantação do sistema](Implantação)
* [Disponibilização dos dados em nuvem](Nuvem)

(ações a serem realizadas/planejamento de IoT com Nimbits e IBM IoT Foundation)

# Resultados
* [Codificação](Codificação)
* [Protótipo Final] (Protótipo)
* [Uso como objeto de aprendizagem](IoT)

# Conclusões