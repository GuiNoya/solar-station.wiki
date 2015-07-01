<p align="center"><img height="20%" width="20%" src="https://upload.wikimedia.org/wikipedia/en/thumb/c/cb/Raspberry_Pi_Logo.svg/512px-Raspberry_Pi_Logo.svg.png"/></p>

## Definição
[Raspberry Pi](https://www.raspberrypi.org/) é uma família de computadores de placa única, do tamanho de um cartão de crédito, desenvolvidos no Reino Unido pela Raspberry Pi Foundation, sem fins lucrativos. Ele se conecta a um monitor, usa mouse e teclado USB, e é capaz de fazer tudo o que se esperaria de um computador, como navegar na internet, rodar vídeos e alterar arquivos de texto. As placas no entanto, não possuem unidades de armazenamento internas, como um disco rígido, mas oferecem entrada para cartões de memória SD/MMC.

Os computadores são compatíveis com sistemas operacionais baseados em GNU/Linux, que são instalados em um cartão de memória a ser acoplado ao Raspberry. A distribuição oficial para a família é a [Raspbian](https://www.raspbian.org/). 

## História
O principal objetivo do projeto é promover o ensino básico de computação e programação nas escolas, pois começou-se a notar o declínio no conhecimento e nas habilidades dos alunos que se inscreviam para cursos de Ciência da Computação nos anos 2000, com a popularização de computadores que não exigiam quase nenhum conhecimento para serem operados.

Os primeiros protótipos surgiram em 2006. O grupo conseguiu que a Broadcom fornecesse o SoC principal por um preço bem abaixo do mercado, US$ 15. No total, como os demais componentes também são de baixo custo, a fundação conseguiu vender cada placa por apenas US$ 35 (Modelo B). Outros modelos surgiram, com mais ou menos componentes, mas o preço nunca passou desse valor. A placa mais barata, do modelo A+ (o hardware do modelo A é mais simples), pode ser encontrada por US$ 20.

## Raspberry Pi 1 Modelo B
A versão usada tem duas portas USB, 512Mb de RAM e uma porta Ethernet de 100Mb, além da saída de áudio, de vídeo, Broadcom BCM2835, CPU ARM1176JZF-S de 700MHz, porta micro USB para alimentação, saída HDMI e pinos GPIO (Entrada/Saída de propósito geral), como os modelos A.

<p align="center"><img height="60%" width="60%" src="https://upload.wikimedia.org/wikipedia/commons/8/84/Raspberry_Pi_Model_B_Rev._2_%28rotated_cropped%29.jpg"/></p>

## Instalação do Raspbian
A imagem do sistema operacional pode ser baixada em [https://www.raspberrypi.org/downloads/](https://www.raspberrypi.org/downloads/). 

O passo seguinte é a instalação no cartão de memória. O site oficial apresenta guias para [Windows](https://www.raspberrypi.org/documentation/installation/installing-images/windows.md), [Linux](https://www.raspberrypi.org/documentation/installation/installing-images/linux.md) e [Mac OS](https://www.raspberrypi.org/documentation/installation/installing-images/mac.md).

**Login padrão**: pi   
**Senha**: raspberry   

Atualizações podem ser instaladas com a seguinte sequência de comandos (dentro do sistema do cartão):
```
sudo apt-get update
sudo apt-get upgrade
sudo reboot
```

Os parâmetros básicos podem ser configurados como segue:
* Rede (os IPs podem ser alterados como necessário):
```
sudo nano /etc/network/interfaces
#iface eth0 inet dhcp
    iface eth0 inet static
    address 10.0.1.5
    netmask 255.255.255.0
    gateway 10.0.1.1
    nameserver 10.0.1.1
```

+ Configurações do sistema (os campos podem ser alterados como necessário):
```
sudo raspi-config
    1. Expand Filesystem
    2. Change User Password
        test
    4. Internationalisation Options
        I2. Change Timezone
            Americas / Brazil
    8. Advanced Options
        A2. Hostname
            mysensors
        A3. Memory Split
            16
Finish
```