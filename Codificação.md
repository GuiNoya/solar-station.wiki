## MySensors
Os códigos usados são apresentados a seguir, com as alterações necessárias para o Pimatic (identificador dos sensores):
* [Gateway](../blob/master/Sketches/SerialGateway.ino) (libraries -> My Sensors -> SerialGateway)
* [Repetidor](../blob/master/Sketches/RepeaterNode.ino) (libraries -> My Sensors -> RepeaterNode)
* [Sensor de Temperatura e Humidade](../blob/master/Sketches/HumiditySensor.ino) (libraries -> My Sensors -> HumiditySensor)
* [Sensor de Luminosidade](../blob/master/Sketches/LightSensor.ino) (libraries -> My Sensors -> LightSensor)
* [Sensor de Movimento](../blob/master/Sketches/MotionSensor.ino) (libraries -> My Sensors -> MotionSensor)

## Pimatic
Sessões no arquivo de configuração [config.json](../blob/master/Pimatic/config.json):
* Plugins: Foram inseridos o [plugin do MySensors](http://pimatic.org/plugins/pimatic-mysensors/) (hoje, em versão Beta, para servir de controlador), 
* Devices:

## Nuvem