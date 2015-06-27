## MySensors
Os códigos usados são apresentados a seguir, com as alterações necessárias para o Pimatic (identificador dos sensores):
* [Gateway](../blob/master/Sketches/SerialGateway.ino) (IDE: libraries -> My Sensors -> SerialGateway)
* [Repetidor](../blob/master/Sketches/RepeaterNode.ino) (IDE: libraries -> My Sensors -> RepeaterNode)
* [Sensor de Temperatura e Humidade](../blob/master/Sketches/HumiditySensor.ino) (IDE: libraries -> My Sensors -> HumiditySensor)
* [Sensor de Luminosidade](../blob/master/Sketches/LightSensor.ino) (IDE: libraries -> My Sensors -> LightSensor)
* [Sensor de Movimento](../blob/master/Sketches/MotionSensor.ino) (IDE: libraries -> My Sensors -> MotionSensor)

## Pimatic
Sessões no arquivo de configuração [config.json](../blob/master/Pimatic/config.json):

* Servidor
```
"httpServer": {
    "enabled": true,
    "port": 80
}
```

* Plugins

```
"plugins": [
    {
      "plugin": "mysensors",
      "driver": "serialport",
      "protocols": "1.4.1",
      "driverOptions": { "serialDevice": "/dev/ttyACM0", "baudrate": 115200 }
    },
    { "plugin": "sysinfo" }
],
```

* Definição dos Dispositivos

```
"devices": [
    {
      "id": "DHT11",
      "name": "DHT11",
      "class": "MySensorsDHT",
      "nodeid": 3,
      "sensorid": [ 0, 1 ]
    },
    {
      "id": "Light",
      "name": "Light",
      "class": "MySensorsLight",
      "nodeid": 1,
      "sensorid": 0
    },
    {
      "id": "PIR",
      "name": "PIR",
      "class": "MySensorsPIR",
      "nodeid": 15,
      "sensorid": 1,
      "resetTime": 8000
    },
    {
      "class": "SystemSensor",
      "id": "syssensor-system",
      "name": "System",
      "attributes": [
        { "name": "cpu" },
        { "name": "memory" },
        { "name": "diskusage", "path": "/" }
      ]
    },
    {
      "class": "SystemSensor",
      "id": "syssensor-temp",
      "name": "System Temp.",
      "attributes": [ { "name": "temperature", "interval": 5000 } ]
    }
],
```

* Usuários: login e privilégios
```
"users": [
    {
      "username": "admin",
      "password": "pimatic",
      "role": "admin"
    }
],
```

```
"roles": [
    {
      "name": "admin",
      "permissions": {
        "pages": "write",
        "rules": "write",
        "variables": "write",
        "messages": "write",
        "events": "write",
        "devices": "write",
        "groups": "write",
        "plugins": "write",
        "updates": "write",
        "database": "write",
        "config": "write",
        "controlDevices": true,
        "restart": true
      }
    }
],
```

## Nuvem

Arquivos utilizados para fazer a sincronização entre o pimatic e Nimbits:

* [`pom.xml`](../blob/master/NimbitsClientPimatic/pom.xml)
* [`NimbitsLimitedClient.java`](../blob/master/NimbitsClientPimatic/src/main/java/com/gg/nimbitsclientpimatic/NimbitsLimitedClient.java)
* [`Database.java`](../blob/master/NimbitsClientPimatic/src/main/java/com/gg/nimbitsclientpimatic/Database.java)
* [`NimbitsClientPimatic.java`](../blob/master/NimbitsClientPimatic/src/main/java/com/gg/nimbitsclientpimatic/NimbitsClientPimatic.java)

O projeto completo está no [repositório]((../tree/master/NimbitsClientPimatic)).