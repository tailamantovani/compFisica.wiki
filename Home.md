# 1. Introdução
<p>O objetivo deste artigo é detalhar a construção de um robô baseado na plataforma Arduino e controlado por uma aplicação Java. Arduino é uma plataforma de prototipagem eletrônica de hardware livre de baixo custo com uma linguagem de programação padrão essencialmente em C/C++.
</p>
<p> Os materias necessários para este tutorial são: </p>
* 1 Arduino
* 1 GPS Shield
* 1 Motor Shield L293D Driver Ponte H 
* 1 Chassi com 4 rodas
* 2 Fontes de 9V
* Fios Jumpers

# 2. Desenvolvimento
## Como funciona
<p> O Rover captura informações enviadas por uma aplicação desenvolvida em Java para determinar o caminho percorrido. As ações possíveis são: mover-se para a frente, para trás, para e esquerda e para a direita ou parar.</p>

## Montagem
<p> O chassi para o Rover possui quatro rodas com um motor DC em cada. Para a alimentação desses motores foi utilizada uma bateria de 9V, para a alimentação do Arduino foi utilizada uma outra bateria de 9V. O restante dos componentes foram fixados em um plataforma de acrílico localizada em cima do chassi. As conexões realizadas entre os componentes são descritas da imagem a seguir. </p>
![](https://www.dropbox.com/s/ihudpql4jbvxvij/esquematico.png?dl=0)

## Programando
<p> Para utilizarmos o motor shield e o gps shield são necessárias as seguintes bibliotecas: AFMotor (https://github.com/adafruit/Adafruit-Motor-Shield-library/zipball/master) e TinyGPS (arduiniana.org/libraries/tinygps/). Após o download, importe as bibliotecas para a IDE do Arduino.

##Aplicação em Java
<p> Como dito anteriormente o intuito da aplicação em Java é desenvolver uma interface que possa comunicar-se com o Rover. Nela é possível definir uma rota que deverá ser percorrida pelo Rover, isso é feito por meio de botões que informam a direção.


