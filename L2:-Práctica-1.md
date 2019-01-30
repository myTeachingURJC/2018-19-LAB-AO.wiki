![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L01/Portada/Portada.png)

# Sesión Laboratorio 2: Práctica 1-2

* **Tiempo**: 2h
* **Fecha**: Miércoles, 30-Enero-2019
* **Objetivos de la sesión**:
  * Comprender mejor el funcionamiento básico de los procesadores
  * Continuar con las prácticas no guiadas de la sesión anterior
 
## Contenido

* [Guión para el profesor](#gui%C3%B3n-para-el-profesor)
* [Desarrollo del guión](#desarrollo-del-gui%C3%B3n-en-construcci%C3%B3n)
  * [Electrónica digital. Circuitos cableados](#electr%C3%B3nica-digital-circuitos-cableados)
* [Actividades NO guiadas](#actividades-no-guiadas)
  * [Reto 2](#reto-2)
  * [Continuar con el guión de la práctica 1](#continuar-con-el-gui%C3%B3n-de-la-pr%C3%A1ctica-1)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Guión para el profesor

* **Electrónica digital**. Máquinas cableadas. Función específica: sumar números (calculadora), contador, Controlador de un robot (seguidor líneas, ir hacia la luz...), apertura de cerradura mediante código...

* **Máquina universal**: el procesador. Funcionamiento interno (cableado) sencillo: Leer instrucción, ejecutar instrucción, leer instrucción, ejecutar instrucción...sin parar. El comportamiento de esa máquina está definido por las instrucciones: Bienvenidos al mundo del software.

* Las **instrucciones** son números (binarios) almacenados en una **memoria**. Un programa es una sucesión de números almacenados en la memoria. Estas instrucciones-números, que entiende el procesador, se denomina **código máquina**

* En nuestro procesador **RISC-V**, estas instrucciones son de **32 bits**. ¿Recuerdas el programa contador de la sesión pasada?: Para el procesador es este: 00100293, 00128293, ffdff06f

* Simulación en pizarra del funcionamiento

* **Lenguaje ensamblador**. Traducción de "humano" a código máquina

## Desarrollo del guión (En construcción)

El guión anterior el profesor lo explicará en clase, oralmente. El material se irá pasando a esta wiki para que cualquiera lo pueda usar/estudiar. Estamos en ello :-) 

### Electrónica digital. Circuitos cableados

En la asignatura de **electrónica digital** aprendisteis a **diseñar** y **construir** circuitos digitales a partir de **puertas lógicas** y **biestables**. Estos circuitoss tienen **existencia física**: hay que colocar los **chips** con estos componentes digitales y unirlos mediante cables 

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L02/electronica-01.png)

(TODO)

## Actividades NO guiadas

### Reto 2

* Con lo poco que sabes hasta ahora... ¿Serías capaz de hacer un programa en ensamblador del RISC-V que calcule en el **registro t3** la sucesión de fibonacci? (1,1,2,3,5,8,13,21...). Usa **sólo** las instrucciones **addi** (para inicializar registros), **add** (para sumar y mover información entre registros) y **j** para hacer el bucle principal

Simula el programa y comprueba que en el resitro t3 aparecen los valores de la sucesión de fibonacci. Como hicimos con el contador, puedes bajar la velocidad de ejecutación (por ejemplo a 5 instrucciones/segundo) para ver cómo t3 va cambiando

### Continuar con el guión de la práctica 1

Continúa experimentando con el simulador RARS. Intenta responder a las cuestiones indicadas en el guión. Hay muchas cosas que todavía no entenderás. ¡No te preocupes! Pero es importante que pienses sobre ellas e intentes comprenderlas por tu cuenta. Así, cuando te lo contemos en la teoría te resultará mucho más fácil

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