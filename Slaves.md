#Visão geral
São os submódulos responsáveis por controlar o display da senha atual e o display da senha anterior.

Estes submódulos são implementados no [PIC16F628A](https://github.com/QueueManager/LED_DisplayModule/blob/175f12ca2fb36be9b15a39f7bc4fe3df6267cf8d/docs/PIC16f628.pdf). Cada slave possui um PIC.

Para que os 6 displays de 7 segmentos funcionem, ligaremos somente um display de cada vez. Entretanto, chavearemos esta ligação tão rápidamente, que o efeito visto pelo usuário será que todos os displays estarão ligados ao mesmo tempo. Para isto, utilizaremos um "contador" que será explicado em breve.

#Índice
* [[Barramentos|https://github.com/QueueManager/LED_DisplayModule/wiki/Slaves#barramentos]]
* [[Contador|https://github.com/QueueManager/LED_DisplayModule/wiki/Slaves#contador]]
* [[Algoritmos|https://github.com/QueueManager/LED_DisplayModule/wiki/Slaves#algoritmos]]

#Barramentos
##Entrada
* 4 bits de dados [RA7|RB7|RB6|RB5]
* 1 bit de interrupção [RB0]
* 1 bit para indentificar o tipo da interrupção [RA5]

##Saída
* 6 bits do contador [RA6|RA4|RA3|RA2|RA1|RA0]
* 4 bits de dados [RB4|RB3|RB2|RB1]

#Contador
O contador deslocará um bit para a esquerda, de forma circular, a cada x segundos. Por exemplo:
>x1x11110

>x1x11101

>x1x11011

>x1x10111

>x1x01111

>x0x11111

>x1x11110

>...

#Algoritmos
##Loop principal
![mainLoop_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/aca58128a683f45bbb7c5c70326b1fb955de8e74/mainLoop.png?raw=true)

##Contador
![counter_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/a514ba068d767530fcd963abef29637f8e21adb8/algorithm/counter.png?raw=true)

##Enviar dados para o display
![sendData_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/a514ba068d767530fcd963abef29637f8e21adb8/algorithm/sendData.png?raw=true)

##Adiquirir dados da entrada
![getDataIn_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/14561130dd446e1250a0a5e402b6cf5a05343339/algorithm/imgs/getDataIn.png)

##Atualizar display
![updateDisplay_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/14561130dd446e1250a0a5e402b6cf5a05343339/algorithm/imgs/updateDisplay.png)

##Receber dados do Master
![receiveData_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/14561130dd446e1250a0a5e402b6cf5a05343339/algorithm/imgs/receiveData.png)
