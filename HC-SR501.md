<p align="center"><img src="pir2.jpg"/></p>

## Especificação
O [HC-SR501](http://www.datasheetspdf.com/PDF/HC-SR501/775434/1) é um sensor infravermelho passivo (PIR) de presença/movimento. Ele é capaz de detectar a mudança de luz infravermelha em seu campo de visão emitida, por exemplo, pela radiação do corpo humano.

O módulo usa o design de sonda alemão LHI778, é de alta sensibilidade e confiabilidade, e tem um consumo baixíssimo de tensão.

Embaixo do sensor, há dois potenciômetros, um para regulagem do tempo de espera para estabilização (2s-7min) e outro para sensibilidade (distância detectável; 3-7m). Girando o potenciômetro no sentido horário, a distância e o tempo aumentam. No sentido contrário, diminuem.

<p align="center"><img src="pir1.jpg"/></p>

O ângulo de detecção é até 120º e trabalha com temperaturas de -15~+70ºC.

Há dois modos de trabalho, determinado por _jumpers_ (também sob o módulo):
* Trigger não repetível (Low): o sensor muda o estado para 'falso'(0) depois do tempo de espera, mesmo que ainda esteja detectando o objeto.
* Trigger repetível (High; Padrão): o sensor continuará em um estado de 'verdadeiro'(1) enquanto o objeto estiver no espaço de detecção.

## Pinagem
O módulo possui 3 pinos: sinal digital, terra e Vcc (5V), normalmente, identificados na placa.