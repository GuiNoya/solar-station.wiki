Os desenhos dos circuitos foram gerados com a ferramenta [Fritzing](http://fritzing.org/home/), versão 0.9.2b.

As protoboards presentes nas imagens servem apenas para auxiliar na mostra dos circuitos dos dispositivos, não precisam ser usadas no circuito real.

## Raspberry
<p align="center"><img src="Raspberry.jpg"/></p>

## nRF24L01+
Respeitando a interface SPI, as conexões foram feitas da forma:

| Pino Transceptor | Pino Arduino |
| :----: | :----: |
| IRQ | 2 |
| MISO | 12 |
| MOSI | 11 |
| SCK | 13 |
| CSN | 10 |
| CE | 9 |

<p align="center"><img src="Wireless.png"/></p>
<p align="center"><img src="Wireless.jpg"/></p>

## DHT11
O pino do sinal foi conectado ao pino 4 da placa.
<p align="center"><img src="DHT.png"/></p>

## HC SR501
O pino do sinal foi conectado ao pino 3 da placa.
<p align="center"><img src="PIR.png"/></p>

## LDR
O pino do sinal foi conectado ao pino A0 da placa.
<p align="center"><img src="LDR.png"/></p>

## Unindo
### Um sensor + rede sem fio
<p align="center"><img src="DHT_Rede.png"/></p>

### Raspberry + rede sem fio
Integração do Arduino com transceptor à Raspberry.
<p align="center"><img src="Raspberry_Rede.jpg"/></p>

### Os 3 sensores
Compartilhamento de voltagem e terra (pode ser necessário usar uma fonte externa de 5V para alimentar parte dos sensores).
<p align="center"><img src="Sensores.png"/></p>