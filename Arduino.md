<p align="center"><img src="https://upload.wikimedia.org/wikipedia/commons/4/42/Arduino_Uno_logo.png"/></p>

## Definição
[Arduino](http://www.arduino.cc/) é uma plataforma física, uma placa de desenvolvimento de hardware e código aberto, que tem como base um microcontrolador (componente eletrônico de potência baixa, formado por processador, memória e dispositivos de entrada e saída, programável) Atmel AVR.

As unidades são compostas por pinos digitais e analógicos para entrada e saída de dados e entrada USB e/ou serial. Elas não possuem recursos de rede, mas podem ser combinadas com outros Arduinos, chamados de _shield_, que oferecem funcionalidades específicas, como rede.

As variações dos componentes criam diferentes versões da plataforma. A maioria dos circuitos oficiais do Arduino são fabricados pela SmartProjects, na Itália.

## História
O primeiro Arduino foi lançado em 2005. O objetivo dos desenvolvedores era oferecer um jeito fácil e barato de criar dispositivos que interagissem com o ambiente (por meio de sensores e atuadores).

O nome vem de um bar em Ivrea, Itália, onde alguns dos fundadores se encontravam.

## Programação
O projeto Arduino oferece um ambiente de desenvolvimento, IDE, chamado Arduino Software, para facilitar a criação dos programas e seu envio à placa Arduino. 

<p align="center"><img src="ide.png"/></p>

A IDE pode ser baixada no [site oficial](http://www.arduino.cc/en/Main/Software) e é compatível com Windows, Linux e Mac OS X.

Enquanto que os códigos são escritos em C e C++, o ambiente é escrito em Java e deriva da IDE dos projetos Processing e Wiring.

Os arquivos salvos são do tipo `.ino` e os códigos (_sketches_) possuem a estrutura:  
```C
#includes    
//declaração de variáveis  
void setup() {...}   
void loop () {...}  
//métodos auxiliares
```  

Na função _setup()_ inicia-se os periféricos, define-se os pinos usados e as configurações iniciais. A função _loop()_ contém o corpo do programa e será executada repetidamente, enquanto o Arduíno estiver ativo.

Antes de subir o código para a placa (Ctrl+U), é bom verificar se o tipo correto de Arduino está selecionado: Ferramentas -> Placa. Além disso, é necessário que a porta correta esteja marcada: Ferramentas -> Porta.

## Arduino Uno
A versão usada no projeto foi o [Arduino Uno](http://www.arduino.cc/en/Main/ArduinoBoardUno), que roda no [Atmega328](http://www.atmel.com/Images/doc8161.pdf). Ele possui 14 pinos de entrada e saída digitais (com  6 provendo saídas PMW) e 6 pinos para entrada e saída de valores analógicos, uma porta USB, um cristal oscilador de 16MHz, uma entrada de alimentação (7-12V), uma conexão ICSP (protocolo para gravação de software no microcontrolador) e um botão de reset.

"Uno" quer dizer "Um" em italiano, e marca o lançamento do Arduino 1.0. É o modelo de referência para a plataforma.

A placa pode ser alimentada pela porta USB, por uma fonte (bateria ou transformador) ou pelo conjunto de pinos de alimentação presentes nela: pino VIN (entrada ou saída de tensão), pinos terra (fechamento dos circuitos), e dois pinos de saída, um de 5V e um de 3,3V.

<p align="center"><img width="70%" height="70%" src="http://upload.wikimedia.org/wikipedia/commons/3/38/Arduino_Uno_-_R3.jpg"/></p>