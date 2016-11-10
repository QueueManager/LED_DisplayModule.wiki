#Visão geral
O submódulo Master é responsável por realizar a interface entre o [módulo atendente](https://github.com/QueueManager/AttendantModule.X) e o display. 

Este submódulo é implementado em um [PIC16F628A](https://github.com/QueueManager/LED_DisplayModule/blob/175f12ca2fb36be9b15a39f7bc4fe3df6267cf8d/docs/PIC16f628.pdf) e possui duas funcinalidades básicas:
* Receber uma senha por meio da comunicação wi-fi.
* Controlar os dois PICs slaves.

#Índice
* [[Barramentos|https://github.com/QueueManager/LED_DisplayModule/wiki/Master#barramentos]]
* [[Wi-fi|https://github.com/QueueManager/LED_DisplayModule/wiki/Master#wi-fi]]
* [[Algoritmos|https://github.com/QueueManager/LED_DisplayModule/wiki/Master#algoritmos]]

#Barramentos
##Entrada
* 1 bit para a recepção (RX) de dados Wi-fi [RB1]
* 1 bit para a transmissão (TX) de dados Wi-fi [RB2]

##Saída
* 4 bits de dados [RA3|RA2|RA1|RA0]
* 1 bit de interrupção [RB3]
* 1 bit para identificar o tipo de interrupção [RB4]
* 1 bit para acionar o buzzer [RA4]

#Wi-fi
##Formato da mensagem recebida
A mensagem recebida deve conter 6 bytes. Esses bytes correspondem a senha que será mostrada no display. Por exemplo:
>02C261

A lista de bytes, em hexadecimal, permitidos é apresentada abaixo:
>0 1 2 3 4 5 6 7 8 9 A C E F
>* A - Caixa Preferencial
>* C - Caixa
>* E - Gerente Preferencial
>* F - Gerente

#Algoritmos
##Fluxo padrão de funcionamento
![standardFlow_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/0c7dccc6da9c9d0d8d401bdbffa0f6aa06216c69/algorithm/standardFlow.png?raw=true)

##Receber uma mensagem via Wi-fi
//TODO

##Enviar dados para um Slave
![sendDataMaster_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/0c7dccc6da9c9d0d8d401bdbffa0f6aa06216c69/algorithm/sendDataMaster.png?raw=true)

##Atualizar senhas
![updateDisplayMaster_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/80a3102a08cfcdb343e582d48a2ca058ab9c30d7/algorithm/updateDisplayMaster.png?raw=true)

##Acionar Buzzer
![triggerBuzzer_algorithm](https://github.com/QueueManager/LED_DisplayModule/blob/80a3102a08cfcdb343e582d48a2ca058ab9c30d7/algorithm/triggerBuzzer.png?raw=true)
