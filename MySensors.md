<p align="center"><img src="http://www.mysensors.org/MySensorsLogo.png"/></p>

## Definição
[MySensors](http://www.mysensors.org/) é uma arquitetura aberta de automação. Ela provê a comunicação sem fio entre a rede (software).

A ideia por trás da arquitetura é combinar a "Internet das Coisas" com o "Faça você mesmo" e criar o "[Internet das Suas Coisas](http://www.mysensors.org/about/iot)", na qual pode-se unir um Arduino, um pequeno rádio transceptor e usar atuadores e sensores para ler e controlar "o mundo".

A plataforma provê [exemplos](http://www.mysensors.org/build/) de como construir os sensores sem fio, a comunicação entre eles, plugins para [controladores](http://www.mysensors.org/controller/), informações sobre os componentes, [fórum](http://forum.mysensors.org/) para discussão, um guia de [compras](http://www.mysensors.org/store/) e, principalmente, as bibliotecas para o Arduino.

## Bilioteca
O primeiro passo é [baixar a biblioteca](http://www.mysensors.org/download/). É recomendado a versão estável mais recente.

O arquivo reúne diversas bibliotecas de código aberto e as versões "MySensors" delas, nas quais os códigos dos sensores/atuadores realizando transmissão dos dados por rede e usando métodos próprios (bibliotecas fundamentais) da plataforma.

Para ver qual o diretório do Arduino Software para bibliotecas: Arquivo -> Preferências -> Local do Sketchbook. Ao extrair o zip, tudo que estiver dentro de Arduino-master/libraries deve ser colocado na pasta libraries que se encontra em tal diretório.

Os códigos podem ser abertos na IDE indo em Arquivo -> Exemplos, selecionando a biblioteca e o _sketch_ desejados.

### Bibliotecas Fundamentais
Além das bibliotecas para sensores e atuadores no geral, há bibliotecas realmente do MySensors, que lida com roteamento da rede de rádio, retransmissão e identificação. Principais classes e métodos usados:
* MySensor.h
 * Instanciação: MySensor ms;
 * ms.begin(mensagem, nodeID): Inicializa o nó, identificando-o.
 * ms.sendSketchInfo("nome", "versão"): Manda as informações do sketch para o controlador.
 * ms.present(sensorID, tipoSensor): Registra os sensores filhos daquele nó.
 * ms.send(MyMessage mensagem): Envia mensagem com os dados lidos.
 * ms.sleep(tempo): Pausa por um período de tempo.
* MyMessage.h
 * MyMessage msg(SensorID, tipo): Instancia uma mensagem (gateway é o destinatário padrão).
 * msg.set(valor): Insere na mensagem o valor da leitura feita.
* MyGateway.h
 * Instanciação: MyGateway mg(PinoCE, PinoCS, TempoInclusão, PinoInclusão, PinoRX, PinoTX, PinoER);
 * mg.begin(): Inicia instância.
 * mg.processRadioMessage(): Vê se uma mensagem foi recebida e a passa adiante. 
 * mg.parseAndSend(bufferComando): Extrai os dados de comando vindos por Serial e trata o comando.

Estrutura básica dos códigos:
```
#include <SPI.h>
#include <MySensor.h>  

#define NODE_ID valor
#define CHILD_ID valor
#define SENSOR_PIN valor

unsigned long SLEEP_TIME = 10000;

MySensor ms;
MyMessage msg(CHILD_ID, tipo);
int ultimaLeitura;

void setup()  
{ 
  ms.begin(NULL, NODE_ID);
  ms.sendSketchInfo("Sensor 2", "1.0");
  ms.present(CHILD_ID, tipo);
}

void loop()      
{     
  int leitura = LêDadosDoPinoDoSensor;
  if (leitura != UltimaLeitura) {
      ms.send(msg.set(leitura));
      ultimaLeitura = leitura;
  }
  ms.sleep(SLEEP_TIME);
}
```

As chamadas de sleep implementam os cenários de espera mais comuns por padrão, mas o valor pode ser alterado como necessário. A ideia de "colocar para dormir" é, inicialmente, ajudar a poupar bateria, caso seja essa a alimentação do circuito. Além disso, cria uma regularidade nas leituras e evita _overhead_ no gateway.