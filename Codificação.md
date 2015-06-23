## MySensors
Os códigos usados são apresentados a seguir, com as alterações necessárias para o Pimatic (identificador dos sensores):
* [Gateway](../blob/master/Sketches/SerialGateway.ino) (libraries -> My Sensors -> SerialGateway)
* [Repetidor](../blob/master/Sketches/RepeaterNode.ino) (libraries -> My Sensors -> RepeaterNode)
* [Sensor de Temperatura e Humidade](../blob/master/Sketches/HumiditySensor.ino) (libraries -> My Sensors -> HumiditySensor)
* [Sensor de Luminosidade](../blob/master/Sketches/LightSensor.ino) (libraries -> My Sensors -> LightSensor)
* [Sensor de Movimento](../blob/master/Sketches/MotionSensor.ino) (libraries -> My Sensors -> MotionSensor)

## Pimatic
Sessões no arquivo de configuração [config.json](../blob/master/Pimatic/config.json):
* Plugins: Foram inseridos o [plugin do MySensors](http://pimatic.org/plugins/pimatic-mysensors/) (hoje, em versão Beta, para servir de controlador), dos [sensores DHT](http://pimatic.org/plugins/pimatic-dht-sensors/), de [informações do sistema](http://pimatic.org/plugins/pimatic-sysinfo/) (temperatura do Arduino, uso de memória, CPU) e o [plugin de frontend](http://pimatic.org/plugins/pimatic-mobile-frontend/), para prover uma interface JQuery.

```
"plugins": [
    {
      "plugin": "mysensors",
      "driver": "serialport",
      "protocols": "1.4.1",
      "driverOptions": {
        "serialDevice": "/dev/ttyACM0",
        "baudrate": 115200
      }
    },
    {
      "plugin": "dht-sensors"
    },
    {
      "plugin": "sysinfo"
    },
    {
      "plugin": "mobile-frontend"
    }
],
```
* Dispositivos:
```
"devices": [
    {
      "id": "DHT11",
      "name": "DHT11",
      "class": "MySensorsDHT",
      "nodeid": 3,
      "sensorid": [
        0,
        1
      ]
    },
    {
      "id": "Light",
      "name": "Light",
      "class": "MySensorsLight",
      "nodeid": 1,
      "sensorid": 0
    },
    {
      "class": "MySensorsPIR",
      "id": "PIR",
      "name": "PIR",
      "nodeid": 15,
      "sensorid": 1,
      "resetTime": 8000
    },
    {
      "class": "SystemSensor",
      "id": "syssensor-system",
      "name": "System",
      "attributes": [
        {
          "name": "cpu"
        },
        {
          "name": "memory"
        },
        {
          "name": "diskusage",
          "path": "/"
        }
      ]
    },
    {
      "class": "SystemSensor",
      "id": "syssensor-temp",
      "name": "System Temp.",
      "attributes": [
        {
          "name": "temperature",
          "interval": 5000
        }
      ]
    }
]
```
## Nuvem