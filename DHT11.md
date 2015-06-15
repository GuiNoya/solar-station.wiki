<p align="center"><img src="https://arduino-info.wikispaces.com/file/view/Temperature-Humidity-DHT11.jpg/545455696/Temperature-Humidity-DHT11.jpg"/></p>

## Especificação

O sensor [DHT11](htttp://akizukidenshi.com/download/ds/aosong/DHT11.pdf) (ou RHT01) é utilizado para medir temperatura e umidade. É um sensor de baixo custo, pequeno tamanho e fácil uso. Existem outros sensores que fazem estas medições, porém as dois mais usados são o DHT11 e DHT22. Uma breve comparação é dada pela seguinte tabela:

|                      | DTH11              | DTH22               |
|:---------------------|:------------------:|:-------------------:|
| Faixa de Umidade     | 20%~80%UR (± 5%UR) | 0%~100%UR (± 2%UR)  |
| Faixa de Temperatura | 0~50°C (± 2°C)     | -40~80°C (± 0.5°C)  |
| Taxa de Amostragem   | 1 vez / seg        | 2 vezes / seg       |

## Pinagem
O componente DHT11 tem 4 pinos, porém apenas 3 são utilizados, com diferentes configurações nos módulos existentes. Respectivamente, em visão frontal, são eles: Vcc, entrada e saída de dados, não utilizado, e terra. Nos módulos, a ordem dos pinos podem variar, portanto é necessário prestar atenção.

Para o Vcc, pode ser utilizado 3.3V, assim como 5V.
<!--Para o pino de dados, deve ser conectado junta ao Vcc, em 3.3V não é necessário usar nenhum resistor, mas é recomendado o uso de um cabo com menos de 20 metros. Já para 5V, para até 20 metros, deve-se usar um resistor _pull-up_ de 5.1KΩ, para distâncias maiores, deve ser analisado o resistor a ser utilizado.-->

## Leitura dos Dados
O pino de dados deve ser conectado ao modo digital do microcontrolador. Para ler os dados, deve-se mandar uma alteração para sinal alto e, em seguida, ler os 40 bits seguintes.

Em tais bits, cada octeto respectivamente, representam: Parte inteira da umidade, parte decimal da umidade, parte inteira da temperatura, parte decimal da temperatura e o último octeto representa a checagem por soma dos dados, ou seja, ao receber os dados é possível validá-los somando os 4 primeiros octetos, esta soma deve ser igual ao último octeto.

Módulos devem ser preferencialmente usados, devido a eles usarem resistores para tentar melhorar a precisão das leituras do sensor.