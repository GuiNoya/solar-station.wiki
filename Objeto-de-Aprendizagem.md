## Modelo Conceitual

O diagrama a seguir apresenta os principais conceitos envolvidos no projeto (domínio de conhecimento), seguindo a "Abordagem Integrada de Modelagem - Conceitual, Instrucional e Didática" (IMA-CID)

<p align="center"><img src="Mapa Conceitual.png"/></p>

## Modelo Instrucional

O modelo instrucional provê informações adicionais sobre os conceitos apresentados (itens de informação; laranjas) e elementos instrucionais (azuis), que complementarão tais itens.

<p align="center"><img src="Mapa Instrucional.png"/></p>

## Metadados
Os metadados descrevem as características relevantes do objeto, auxiliando em sua busca e provendo uma visão completa simplificada. Um exemplo usando o padrão LOMv1.0 pode ser o seguinte.

```xml
<?xml version="1.0" encoding="UTF-8"?>
<lom xmlns="http://ltsc.ieee.org/xsd/LOMv1p0">
	<general>
		<title>
			<langstring xml:lang="pt-br">Utilizar a Internet das Coisas para monitoramento de uma estação solar</langstring>
		</title>
		<language>pt-br</language>
		<description>
			<langstring xml:lang="pt-br">Neste documento, é apresentado uma maneira de monitorar uma estação solar com Arduinos e sensores específicos, mandando os valores capturados para um plataforma de nuvem. Utiliza a biblioteca MySensors, o framework Pimatic e a nuvem Nimbits.</langstring>
		</description>
		<keyword>
			<langstring xml:lang="pt-br">Arduino</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">Estação solar</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">IoT</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">MySensors</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">Pimatic</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">Nimbits</langstring>
		</keyword>
		<coverage>
			<langstring xml:lang="pt-br">Século 21</langstring>
		</coverage>
		<structure>networked</structure>
		<aggregationlevel>3</aggregationlevel>
	</general>
	<lifecycle>
		<version>
			<langstring xml:lang="pt-br">1.0-git-wiki</langstring>
		</version>
		<status>final</status>
		<contribute>
			<role>author</role>
			<entity>BEGIN:VCARD
			N:Oliveira;Piezzoti;Gabrielle
			FN:Gabrielle Piezzoti Oliveira
			EMAIL;TYPE=INTERNET:gabrielle793@hotmail.com
			TITLE:Author
			END:VCARD
			</entity>
			<date>2015</date>
		</contibute>
		<contribute>
			<role>author</role>
			<entity>BEGIN:VCARD
			N:Noya;Pereira;Guilherme
			FN:Guilherme Pereira Noya
			EMAIL;TYPE=INTERNET:gui.noya@gmail.com
			TITLE:Author
			END:VCARD
			</entity>
			<date>2015</date>
		</contribute>
	</lifecycle>
	<metametadata>
		<contribute>
			<role>author</role>
			<entity>BEGIN:VCARD
			N:Oliveira;Piezzoti;Gabrielle
			FN:Gabrielle Piezzoti Oliveira
			EMAIL;TYPE=INTERNET:gabrielle793@hotmail.com
			TITLE:Author
			END:VCARD
			</entity>
			<date>2015</date>
		</contibute>
		<contribute>
			<role>author</role>
			<entity>BEGIN:VCARD
			N:Noya;Pereira;Guilherme
			FN:Guilherme Pereira Noya
			EMAIL;TYPE=INTERNET:gui.noya@gmail.com
			TITLE:Author
			END:VCARD
			</entity>
			<date>2015</date>
		</contribute>
		<metadataschema>LOMv1.0</metadataschema>
		<language>en</language>
	</metametadata>
	<technical>
		<format>text/markdown</format>
		<format>image/png</format>
		<format>image/jpeg</format>
		<format>application/zip</format>
		<size>3956027</size>
		<location>https://github.com/GuiNoya/solar-station/wiki</location>
		<requirement>
			<type>operating system</type>
			<name>multi-os</name>
		</requirement>
		<requirement>
			<type>image viewer</type>
			<name>any</name>
		</requirement>
		<installationremarks>
			<langstring xml:lang="pt-br">Abrir os arquivos em markdown, e quando houver imagem, acha-lá na página.</langstring>
		</installationremarks>
		<otherplatformrequirements>
			<langstring xml:lang="pt-br">Ambiente de execução Java</langstring>
		</otherplatformrequirements>
		<duration>PT7H</duration>
	</technical>
	<educational>
		<interactivitytype>expositive</interactivitytype>
		<learningresourcetype>narrative text</learningresourcetype>
		<interactivitylevel>medium</interactivitylevel>
		<semanticdensity>medium</semanticdensity>
		<intededenduserrole>leaner</intededenduserrole>
		<context>other</context>
		<typicalagerange>
			<langstring xml:lang="pt-br">15-</langstring>
		</typicalagerange>
		<difficulty>medium</difficulty>
		<typicallearningtime>PT7H</typicallearningtime>
		<description>
			<langstring xml:lang="pt-br">Ler os documentos presentes no objeto.</langstring>
		</description>
		<language>pt-br</language>
	</educational>
	<rights>
		<cost>no</cost>
		<copyrightandotherrestrictions>no</copyrightandotherrestrictions>
	</rights>
	<annotation>
	</annotation>
	<classification>
		<purpose>educational objective</purpose>
		<taxonpath>
			<source>
				<langstring xml:lang="pt-br">Computing Classification System, 2012 Revision, ACM</langstring>
			</source>
			<taxon>
				<id>B.2.8</id>
				<entry>
					<langstring xml:lang="en">Sensor devices and platforms</langstring>
				</entry>
			</taxon>
			<taxon>
				<id>C.2.3</id>
				<entry>
					<langstring xml:lang="en">Sensor Networks</langstring>
				</entry>
			</taxon>
		</taxonpath>
		<description>
			<langstring xml:lang="pt-br">Ensinar uma pessoa a utilizar computação embarcada e IoT com Arduino, Raspberry Pi e IoT.</langstring>
		</description>
		<keyword>
			<langstring xml:lang="pt-br">IoT</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">Arduino</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">Estação Solar</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">MySensor</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">Pimatic</langstring>
		</keyword>
		<keyword>
			<langstring xml:lang="pt-br">Nimbits</langstring>
		</keyword>
	</classification>
</lom>
```