<p align="center"><img width="50%" height="50%" src="https://upload.wikimedia.org/wikipedia/commons/0/07/NRF24l01_Nordic_Semiconductor_radio.JPG"/></p>

Um modo de criar uma rede sem fio é com o módulo NRF24L01+.

## Especificação
O módulo usa o transceptor (transmissor e receptor) de radio frequência [NRF24L01+](http://www.mysensors.org/radio/nRF24L01Plus.pdf), da Nordic, que trabalha em uma frequência de 2.4GHz, possui uma pequena antena embutida (que opera em até 2Mbps) e funciona com alimentação de 1.9-3.6V. Seu regulador de tensão interno possibilita que seja ligado em 3.3V ou 5V.

## Pinagem
O módulo possui 8 pinos, como apresentados na imagem a seguir. Como ele usa a interface SPI do Arduino, os pinos de MISO, MOSI e SCK devem, necessariamente, serem conectados nos respectivos pinos da placa.

<p align="center"><img src="WIFI.png"/></p>

A tabela a seguir explica a função de cada pino.

| Pino | Função |
| :--: | :----: |
| IRQ | Interrupção |
| MISO | Master IN Slave OUT (Dados do Escravo para o Mestre) |
| MOSI | Master OUT Slave IN (Dados do Mestre para o Escravo) |
| SCK | Clock de Sincronização do Escravo e do Mestre |
| CSN | Seleção de Chip |
| CE | Habilitar Comunicação (RX/TX)| 
| VCC | 3,3V |
| GND | Terra |
