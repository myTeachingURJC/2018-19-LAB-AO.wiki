![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/portada/Portada.png)

# Sesión Laboratorio 8: Práctica 4-1

* **Tiempo**: 2h
* **Fecha**: Viernes, 15-Marzo-2019
* **Objetivos de la sesión**:
  * TODO

## Contenido

* [Guión para el profesor](#gui%C3%B3n-para-el-profesor)
* [Introducción](#introducci%C3%B3n)
* [Subrutinas y programa principal](#subrutinas-y-programa-principal)
* [Las instrucciones jal / ret](#las-instrucciones-jalret)
* TODO
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Guión para el profesor

* Explicar el concepto de subrutina
* Organizar y estructurar
* Llamada y retorno. ¡Retorno al punto desde el que se llamó!
* Programa principal y subrutinas
* TODO

## Introducción

Ya sabemos realizar saltos (condicionales o no) para lograr que el micropocesador ejecute instrucciones situadas en **otras posiciones de memoria**. En esta sesión aprenderemos a hacer **subrutinas**, que son trozos de código que realizan una **función específica**, y que al terminar **devuelven el control** a punto siguiente en el que **fueron invocadas**. Esto es importantísimo, porque nos permite **reutilizar** código fácilmente, y **organizar** nuestros programas. Para resolver un problema complejo, **dividimos** el código en trozos más pequeños: **las subrutinas**

## Subrutinas y programa principal

Una primera **organización** de nuestros programas es en **programa principal** y **subrutinas**. El programa principal es lo que se comienza a ejecutar, cuando el sistema operativo nos pasa el control. Parte de las **tareas** de  nuestro programa las hemos movido a **subrutinas**, para organizarlo y estructuralo mejor

En este dibujo vemos un **ejemplo** de funcionamiento. Tenemos el programa dividido en **dos partes**: **el programa principal** y **una subrutina**, que se invoca dos veces. Al alimentarse el sistema, se empieza a ejecutar el **Sistema operativo**. En un momento determinado le pasa el control a nuestro programa (0). 

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/src/subrutina-1.svg?sanitize=true)

En (1) se hace una **llamada a la subrutina**. El microprocesador **salta** a esta subrutina y comienza a ejecutar su **primera instrucción** (2). Al cabo de un rato alcanza la **última instrucción** (3) y **retorna** al programa principal. El microprocesador continua ejecutando las instrucciones siguientes a la instrucción de llamada a la subrutina (4). En otro momento, el programa principal vuelve a **llamar a la subrutina** (5), y el micro salta de nuevo a la **primera instrucción** (6). Ejecuta la subrutina por segunda vez y llega al final (7). Se vuelve a **retornar** al programa principal. Esta operación de retorno es en realidad un **salto hacia atrás**, pero ahora se ejecuta a una nueva posición(8). Este es el comportamiento que define a las subrutinas: **SIEMPRE RETORNAN AL PUNTO SIGUIENTE DESDE EL QUE FUERON LLAMADAS**

Finalmente el programa principal **termina** y le pasa el control al **sistema operativo**(9)

## Las instrucciones jal/ret

* Ejemplo basico de jal - ret
* Paso de parámetros
* Convertir a funciones los programas de la práctica anterior
* TODO: Acceso al display de 7 segmentos simulado


## Actividades NO guiadas

* **Guión práctica 4**: []()

# Autores

* Katia Leal Algara
* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Simulador RARS, en github](https://github.com/TheThirdOne/rars)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)