#Visão geral
>É o responsável por controlar o display da senha atual. É implementado em um PIC16F628A.

Para que os 6 displays de 7 segmentos funcionem, ligaremos somente um display de cada vez. Entretanto ligaremos eles de forma

#Barramentos
##Entradas
* 4 bits de dados [RA7|RB7|RB6|RB5]
* 1 bit de interrupção [RB0]
* 1 bit para indentificar o tipo da interrupção [RA5]

##Saídas
* 6 bits do contador [RA6|RA4|RA3|RA2|RA1|RA0]
* 4 bits de dados [RB4|RB3|RB2|RB1]

#Algoritmos
