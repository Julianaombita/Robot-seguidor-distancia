# Robot seguidor por distancia con STM32

## Integrantes
- Juliana Ombita
- Elkin Nez

## Descripción
Este proyecto corresponde a la Práctica 5, donde se implementa un sistema que ajusta la velocidad de un motor según la distancia medida por un sensor ultrasónico HC-SR04.

El sistema utiliza control PWM y temporizadores del microcontrolador STM32.

## Funcionamiento
- Si el objeto está lejos → aumenta velocidad  
- Si está cerca → disminuye velocidad  
- Si está muy cerca → se detiene  

## Estructura
- `codigo/integracion_final/main.c`: implementación final del sistema

## Nota
El sistema fue probado parcialmente, presentando variaciones debido a ruido del sensor y condiciones del montaje físico.
