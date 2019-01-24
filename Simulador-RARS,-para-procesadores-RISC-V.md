![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/RISC-V-Logo-2.jpg)

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/rars-01.png)

# Contenido

* [Introducción](#introducci%C3%B3n)
* [Arrancando el simulador RARS](#arrancando-el-simulador-rars)
  * [Ejecución en los latoratorios Linux de la ETSIT de la URJC](#ejecuci%C3%B3n-en-los-laboratorios-linux-de-la-etsi-de-telecomunicaci%C3%B3n-de-la-urjc)
  * [Instalación en Ubuntu 18.04](#instalaci%C3%B3n-en-ubuntu-1804)
* [Probando un programa hola mundo](#probando-un-programa-hola-mundo)
* [Reto 1: Modificar el texto a imprimir](#reto-1-modificar-el-texto-a-imprimir)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

# Introducción

En esta asignatura trabajaremos con el [procesador RISC-V](https://es.wikipedia.org/wiki/RISC-V), aprendiendo a programarlo en **ensamblador** para comprender su **arquitectura interna**

Los programas los ejecutaremos en el [simulador RARS](https://github.com/TheThirdOne/rars), que es **libre** y **multiplataforma**

# Arrancando el simulador RARS

El simulador RARS es **libre** y **multiplataforma** (Linux, Max, Windows). Sólo hay que instalar la máquina virtual de Java 10, descargar el RARS y ejecutarlo

## Ejecución en los laboratorios LINUX de la ETSI de Telecomunicación de la URJC

En los [laboratorios de Linux](https://labs.gsyc.urjc.es/) de la **ETSIT** de la **URJC** ya está todo listo para ejecutar el **entorno RARS**. Sólo tienes que entrar en tu cuenta, pinchar en la parte superior en **Activities**, teclear rars y ejecutarlo:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/rars-02.gif)

Nos aparecerá una **pantalla** como la siguiente

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/rars-03.png)

## Instalación en Ubuntu 18.04

Sigue los siguientes pasos:

* Instala **Java 10**. Desde un terminal ejecuta:

```
sudo apt-get install default-jdk
```
* **Descarga el fichero** [rars.jar](https://github.com/TheThirdOne/rars/releases/download/v1.1/rars.jar), que tiene la versión 1.1 del RARS

* **Dar permisos de ejecución** al fichero rars.jar y hacer doble click. Aparecerá la ventana principal del simulador

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/rars-04.gif)

* Otra posibilidad es ejecutarlo desde la **terminal**, mediante este comando:

```
java -jar rars.jar
```

¡Ya tenemos el entorno listo para aprender **RISC-V**! :-)

# Probando un programa hola mundo

Arrancamos el simulador. Todavía **NO lo sabemos manejar**, ni sabemos nada del **procesador MIPS**, pero vamos a **ejecutar nuestro primer programa** para comprobar que todo está funcionando, y familiarizarnos un poco con el entorno

* **Paso 1:** Descargar el fichero en ensamblador con el programa hola mundo: [hola_mundo.asm](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/downloads/hola_mundo.asm) (Pulsar el botón derecho y la opción "Save Link as...")

El **programa** es este:

```asm
#-- Programa hola mundo en RISC-V
#-- Esto son comentarios
	.data
str:	.asciz "Hola mundo en RISC-V!\n"
	
	.text
	
main:	
	
	la a0, str
	li a7, 4   
	ecall
	
	li a7, 10
	ecall
	
```

* **Paso 2**: Abrir el fichero desde el entorno

Usando la opción **File/Open** abrimos el fichero **hola_mundo.asm**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/rars-05.gif)

* **Paso 3**: Ensamblamos el programa

Esta acción **analiza** el programa en **ensamblador** y genera el **código máquina**. Esto ya lo veremos, pero el código máquina es el verdadero programa que entiende el procesador, y que se **almacena en memoria**

Para ensamblar pinchamos en la herramienta **Assemble**. Si todo ha ido bien, y el programa no tiene errores de sintáxis, se nos cambia automáticamente a la **pestaña Execute** donde podemos ver el contenido de la **memoria** (aunque ahora no entendemos nada todavía)

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/rars-06.gif)

Podemos volver a la pestaña donde estaba nuestro **programa original** pinchando en **Edit**. En la consola en la parte inferior nos aparece un **mensaje** indicando que el **ensamblado** se ha realizado **correctamente**:

```
Assemble: operation completed successfully.
```

* **Paso 4**: Ejecutar el programa

Para ejecutar el programa pinchamos en el botón de **Run** en la parte superior. En la parte inferior nos aparecen **dos mensajes**, uno que lo ha generado **nuestro programa**, y otro del simulador indicando que el **programa se ha terminado de ejecutar**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/rars-07.gif)

Sí, efectivamente, este programa Hola mundo **saca por pantalla** la cadena: 

```
Hola mundo en RISC-V!
```
**¡Hemos ejecutado nuestro primer programa en el procesador RISC-V!**

* **Paso 5**: Volver a ejecutar el programa

Normalmente, para probar nuestros programas tendremos que **ejecutarlos varias veces**. Para volver a ejecutarlo **borramos la consola** inferior (opcional) pulsando el **botón Clear**. A continuación pinchamos en el **botón RESET MIPS**, en la parte superior, y volvemos a **ejecutar el programa** como en el paso anterior

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/simulador-rars/rars-08.gif)

# Reto 1: Modificar el texto a imprimir

¿Serás capaz de **modificar el programa** hola mundo para que saque por pantalla **otra cadena diferente** en vez de la actual?

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-11.png)

# Autores

* [Juan González-Gómez](https://github.com/Obijuan) (Obijuan)
* [Katia Leal Algara ](https://gsyc.urjc.es/~katia/)

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/logos-urjc-gsyc-peloto-jderobot.png)

# Licencia

![](https://github.com/Obijuan/digital-electronics-with-open-FPGAs-tutorial/raw/master/wiki/portada/attribution-share-alike-creative-commons-license.png)

# Enlaces

* [Simulador RARS](https://github.com/TheThirdOne/rars)
* [Procesador RISC-V](https://es.wikipedia.org/wiki/RISC-V)
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
* [Laboratorios de Linux de la URJC](https://labs.gsyc.urjc.es/)




