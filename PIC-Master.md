#Visão geral
O submódulo Master é responsável por realizar a interface entre o [módulo atendente]() e o display. 

Este submódulo é implementado em um PIC16F688 e possui duas funcinalidades básicas:
* Receber uma senha por meio da comunicação wi-fi.
* Controlar os dois PICs slaves.

#Barramentos
##Entrada
* n bits para a comunicação wi-fi

##Saída
* 4 bits de dados
* 1 bit de interrupção
* 1 bit para identificar o tipo de interrupção
* m bits para acionar o buzzer

#Wi-fi
##Formato da mensagem recebida
A mensagem recebida deve conter 6 bytes. Esses bytes correspondem a senha que será mostrada no display.

A lista de bytes, em hexadecimal, permitidos é apresentada abaixo:
>0 1 2 3 4 5 6 7 8 9 A C E F


#Algoritmos


