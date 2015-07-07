O termo “Internet das Coisas” (Internet of Things – IoT) surgiu em 1999, quando Kevin Ashton, cofundador do Centro Auto-ID, no MIT (Instituto de Tecnologia de Massachusetts), o mencionou em uma apresentação. Ele explica que os dados até então eram gerados pelas pessoas (apertando um botão, digitando, lendo um código de barras). Mas as pessoas têm atenção e tempo limitados, além de cometerem erros. Se os computadores soubessem tudo sobre as coisas, usando dados obtidos sem ajuda humana, poderíamos monitorar e gerenciá-los com uma grande redução de custo, tempo e perdas. Eles nos diriam quando algo acabou, se estragou, se precisa ser trocado, etc.

Pode-se dizer que a ideia pregada pela “Internet das Coisas” é prover uma integração de “coisas” físicas em uma rede, sem precisar de interação direta com um humano, permitindo que os computadores leiam, observem e entendam o mundo 'sozinhos' (com a ajuda de ferramentas e técnicas específicas).

Essas “coisas” são, necessariamente, objetos eletrônicos, pois precisarão ter um identificador único associado a eles e transmitirão dados por uma rede, mas podem estar em diversos locais, como um microchip dentro de um animal de estimação, um monitor cardíaco de uma pessoa, um sensor ligado a alimentos perecíveis em um mercado.

Esta wiki trata da descrição de um projeto de IoT envolvendo estações solares.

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
* [Tranceptor wireless nRF24L01+](nRF24L01 Plus)
* [Raspberry Pi 1 Modelo B](Raspberry Pi)
* [Estrutura de produtos](BOM)

## Software
* [MySensors e bibliotecas para sensores](MySensors)
* [Pimatic e plugins](Pimatic)
* [Nimbits](Nimbits)

# Método
* [Implantação do sistema](Implantação)
* [Montagem do hardware](Montagem do Hardware)
* [Disponibilização dos dados em nuvem](Nuvem)
* [Codificação](Codificação)

# Uso como objeto de aprendizagem

Um objeto de aprendizagem é um recurso digital de transmissão de conhecimento (ensino) colaborativa e interativa. A ideia é que esses objetos possam ser reutilizados e recombinados para criar diferentes sequências de aprendizado, seja em diferentes cursos, diferentes contextos e por diferentes pessoas.

Esses objetos podem ser disponibilizados como páginas web, animações, vídeos, etc., e ficam em repositórios.

[Objetos de aprendizado deste projeto](Objeto de Aprendizagem)

# Conclusões