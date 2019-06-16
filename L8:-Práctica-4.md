![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/portada/Portada.png)

# Sesión Laboratorio 8: Práctica 4-1

* **Tiempo**: 2h
* **Fecha**: Viernes, 15-Marzo-2019
* **Objetivos de la sesión**:
  * Aprender el funcionamiento de las subrutinas
  * Saber utilizar las instrucciones jal/ret
  * Practicar con el paso de parámetros a subrutina, y lectura del valor de retorno
  * Tener un primer contacto con el convenio de uso de los registros

## Contenido

* [Guión para el profesor](#gui%C3%B3n-para-el-profesor)
* [Introducción](#introducci%C3%B3n)
* [Subrutinas y programa principal](#subrutinas-y-programa-principal)
* [Las instrucciones jal / ret](#las-instrucciones-jalret)
  * [Ejemplo 1: Mi primera subrutina](#ejemplo-1-mi-primera-subrutina)
  * [Ejercicio 1](#ejercicio-1)
* [El registro ra](#el-registro-ra)
* [Paso de parámetros](#paso-de-par%C3%A1metros)
  * [Ejemplo 2: Paso de un parámetro](#ejemplo-2-paso-de-un-par%C3%A1metro)
  * [Ejercicio 2](#ejercicio-2)
  * [Ejemplo 3: Valor de retorno](#ejemplo-3-valor-de-retorno)
* [Convenio de uso de los registros](#convenio-de-uso-de-los-registros)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Guión para el profesor

* Explicar el concepto de subrutina
* Organizar y estructurar
* Llamada y retorno. ¡Retorno al punto desde el que se llamó!
* Programa principal y subrutinas
* Instrucciones jal/ret
* Ejemplo de imprisión de cadenas
* Registro ra
* Paso de parámetros
* Convenio de uso de registros

## Introducción

Ya sabemos realizar saltos (condicionales o no) para lograr que el micropocesador ejecute instrucciones situadas en **otras posiciones de memoria**. En esta sesión aprenderemos a hacer **subrutinas**, que son trozos de código que realizan una **función específica**, y que al terminar **devuelven el control** a punto siguiente en el que **fueron invocadas**. Esto es importantísimo, porque nos permite **reutilizar** código fácilmente, y **organizar** nuestros programas. Para resolver un problema complejo, **dividimos** el código en trozos más pequeños: **las subrutinas**

## Subrutinas y programa principal

Una primera **organización** de nuestros programas es en **programa principal** y **subrutinas**. El programa principal es lo que se comienza a ejecutar, cuando el sistema operativo nos pasa el control. Parte de las **tareas** de  nuestro programa las hemos movido a **subrutinas**, para organizarlo y estructuralo mejor

En este dibujo vemos un **ejemplo** de funcionamiento. Tenemos el programa dividido en **dos partes**: **el programa principal** y **una subrutina**, que se invoca dos veces. Al alimentarse el sistema, se empieza a ejecutar el **Sistema operativo**. En un momento determinado le pasa el control a nuestro programa (0). 

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/src/subrutina-1.svg?sanitize=true)

En (1) se hace una **llamada a la subrutina**. El microprocesador **salta** a esta subrutina y comienza a ejecutar su **primera instrucción** (2). Al cabo de un rato alcanza la **última instrucción** (3) y **retorna** al programa principal. El microprocesador continua ejecutando las instrucciones siguientes a la instrucción de llamada a la subrutina (4). En otro momento, el programa principal vuelve a **llamar a la subrutina** (5), y el micro salta de nuevo a la **primera instrucción** (6). Ejecuta la subrutina por segunda vez y llega al final (7). Se vuelve a **retornar** al programa principal. Esta operación de retorno es en realidad un **salto hacia atrás**, pero ahora se ejecuta a una nueva posición(8). Este es el comportamiento que define a las subrutinas: **SIEMPRE RETORNAN AL PUNTO SIGUIENTE DESDE EL QUE FUERON LLAMADAS**

Finalmente el programa principal **termina** y le pasa el control al **sistema operativo**(9)

Este concepto de subrutina, en realidad ya lo conocemos. Las **llamadas al sistema**, que aprendimos en la [práctica 2](https://github.com/myTeachingURJC/2018-19-LAB-AO/wiki/L4:-Pr%C3%A1ctica-2) son una especie de **subrutinas del sistema operativo**. Al invocar uno de sus servicios, se ejecuta y devuelve el control al punto desde el que se llamó (instrucción siguiente a ecall)

## Las instrucciones jal/ret

Para llamar a una subrutina usamos la **instrucción jal**, y para **retornar** de ella, la **pseudoinstrucción ret**. Vamos a hacer nuestro primer ejemplo para entender los conceptos

Partimos de un **ejemplo** que ya conocemos: un programa que **imprime** una mensaje en la **consola**


```asm
-- Programa de pruebas
#-- Imprime OK en la consola y termina

	.data
msg:	.asciz "OK!\n"

	.text

	#-- Imprimir mensaje
	la a0, msg
	li a7,4
	ecall

	#--- Terminar
	li a7, 10
	ecall
```

**Escribir** el programa en el simulador y **ejecutarlo**

### Ejemplo 1: Mi primera subrutina

Este mini-programa vamos a **dividirlo** en dos: el programa principal y la **subrutina**, que la denominaremos **print_ok**

```asm
#-- Mi primera subrutina
#-- Imprimir dos veces en la consola el 
#-- mensaje OK

	.data
msg:	.asciz "OK!\n"

	.text

#----- Programa principal

	#-- Imprimir mensaje
	jal print_ok
	
	#-- Imprimir el mensaje otra vez
	jal print_ok

	#--- Terminar
	li a7, 10
	ecall
	
#-- Subruina para imprimir el mensaje de OK	
print_ok:  la a0, msg
	   li a7, 4
	   ecall
	   
           #-- Retorno de la subrutina
	   ret
```

Al comenzar el programa principal **llamamos a la subrutina** con la instrucción:

```asm
jal print_ok
```

El micro realiza un salto a la etiqueta **print_ok**, y ejecuta **todo el código de la subrutina** hasta que llega a la instrucción **ret**

```asm
#-- Retorno de la subrutina
ret
```

 y devuelve el control al **programa principal**. A continuación se vuelve a invocar a la subrutina, una segunda vez y ocurre lo mismo. Por último se devuelve el control al sistema operativo invocando el **servicio de exit** (código 10)

Al **ejecutar** el programa veremos los dos mensajes de OK en la **consola**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/subrutina-01.png)

En esta **animación** se muestra la **simulación** paso a paso, y se pueden apreciar los **saltos hacia adelante** (llamadas a subrutina) y los **saltos hacia atrás** (retorno de subrutina)

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/subrutina-02.gif)

### Ejercicio 1

**Modifica** el programa para que se realicen **5 llamadas** a la **subrutina print_ok**, y que el mensaje se imprima 5 veces (NO uses bucles). **Simula** el programa y observa los saltos hacia a atrás que realiza el microprocesador al **retornar** de la subrutina. ¿Cómo sabe el microprocesador a dónde tiene que saltar cada vez?

## El registro ra

Cada vez que se ejecuta la **instrucción jal** se **guarda** la dirección de la siguiente instrucción en el **registro ra** (return address). Esta es la dirección a la que se debe retornar una vez finalizada la subrutina

El **registro ra** es en realidad el **registro x1**. Es un registro de propósito general, que se puede usar para cualquier otra cosa. Sin embargo, se ha establecido el **convenio** de usarlo con el **propósito específico** de almacenar la dirección de retorno. Por ello, **NO DEBEMOS USARLO NUNCA CON OTROS FINES**

La **instrucción ret** realiza un salto a la dirección contenida en el **registro ra**

Las instrucciones **jal / ret** son en realidad **pseudoinstrucciones**. Para entender su funcionamiento metemos en el simulador el siguiente código:

```asm
.text
	
	jal subrutina
	
	li a7, 10
	ecall
	
subrutina:
	ret
```

Al **ensamblarlo**, comprobamos en qué **instrucciones básicas** se convierten:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/subrutina-03.png)

La **instrucción jal x1, 6** almacena la dirección de la siguiente instrucción en el **registro x1** y realiza un salto de 6 medias palabras hacia adelante (3 instrucciones)

La **instrucción jalr x0,x1,0** es una variante de jal que salta a la dirección almacenada en **x1 + 0** y almacena en x0 la dirección de la siguiente instrucción (pero como sabemos, el registro x0 es siempre 0)

## Paso de parámetros

Tanto el **programa principal** como la **subrutina** se intercambian **información**. El programa principal envía información mediante los **parámetros de entrada** y la subrutina devuelve información mediante los **valores de retorno**

El **convenio** establecido para el **paso de parámetros** y de **valores de retorno** es el siguiente:

* El **programa principal** envía datos a la subrutina mediante los **registros a0-a7** (¡¡¡Y SÓLO ESOS!!!)
* La **subrutina** devuelve los **valores de retorno** en los **registros a0 y a1**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/subrutina-04.png)

### Ejemplo 2: Paso de un parámetro

Vamos a partir de este **programa** que imprime en la consola el número de caracteres indicados

```asm
# Programa para imprimir le numero de caracteres indicados

	.text
	
	#-- Pedir al usuario el numero de caracteres a imprimir
	li a7, 5
	ecall    # ReadString
	
	#-- En a0 se encuentra el número introducido
	#-- t0: numero de caracteres a imprimir
	mv t0, a0

bucle:	
	#-- Cuando el numero de caracteres sea 0 se termina
	beq t0, zero, fin
	
	#-- Imprimir un caracter
	li a0, '#'
	li a7, 11
	ecall   #-- PrintChar
	
	#-- Queda un caracter menos
	addi t0,t0,-1
	b bucle
	
	#-- Terminar
fin:	li a7, 10
	ecall   # Exit
```

Lo **ejecutamos**. Si introducimos por ejemplo el **valor 25** nos aparecerá esto:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/subrutina-05.png)

Ahora lo vamos a dividir en un programa principal y una subrutina. La subrutina se llamará **print_linea**, y se le pasa como **parámetro** la **longitud de la línea** a imprimir en la consola, en caracteres

Aplicando el **convenio de paso de parámetros**, la longitud de la línea la pasaremos a través del **registro a0**. El **programa principal** pide al usuario la logitud de la línea e imprime **dos líneas**

```asm
# Subrutina para imprimir lineas en la consola
# de la longitud indicada
# El programa principal pide la longitud al usuario
# e imprime dos líneas

	.text
	
	#-- Pedir al usuario el numero de caracteres a imprimir
	li a7, 5
	ecall    # ReadString
	
	#-- Guardamos el numero en s0
	mv s0, a0
	
	#-- Imprimir una linea
	jal print_linea
	
	#-- Recuperar la longitud de 
	#-- Imprimir la segunda linea
	mv a0, s0
	jal print_linea
	
	#-- Terminar
	li a7, 10
	ecall   # Exit
	
	
#------------------------------------------------	
#-- Subrutina: Imprimir una linea de caracteres
#-- Parametros de entrada:
#--   a0: Longitud de la linea, en caracteres	
#-- Valores de retorno:
#--   Ninguno
#------------------------------------------------
print_linea:

	#-- t0: numero de caracteres a imprimir
	mv t0, a0
bucle:	
	#-- Cuando el numero de caracteres sea 0 se termina
	beq t0, zero, fin_print_linea
	
	#-- Imprimir un caracter
	li a0, '#'
	li a7, 11
	ecall   #-- PrintChar
	
	#-- Queda un caracter menos
	addi t0,t0,-1
	b bucle

fin_print_linea:

	#-- Imprimmir un salto de linea
	li a0, '\n'
	li a7, 11
	ecall   #-- PrintChar
	
	#-- Retorno de la subrutina
	ret

```

Lo **ejecutamos** y lo probamos. Si introducimos el valor 10, por ejemplo, esto es lo que obtenemos:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/subrutina-06.png)

Este programa es muy simple, y parece inofensivo, pero ¡Cuidado!. Tras realizar la primera llamada a la subrutina, **NO PODEMOS SUPONER QUE EL REGISTRO a0 mantiene su valor**.  De hecho, si lo suponemos, estamos **violando el convenio de uso de registros**

Por ello, antes de llamar a la subrutina por segunda vez, tenemos que asignar de nuevo el valor a a0

### Ejercicio 2

**Modifica** el programa anterior para que se pasen **dos parámetros** a la subrutina: uno con la longitud y otra con el **carácter a imprimir en la línea**. El programa principal debe pedir al usuario que introduzca la longitud primero y el carácter después

### Ejemplo 3: Valor de retorno

Este es un **prorama de ejemplo** que calcula la **suma de los n primeros números naturales** y devuelve el resultado. El **parámetro de entrada es n** y el **valor de retorno** es la suma pedida. El **programa principal** pide al usuario el parámetro n, llama a la subrutina pasándole este parámetro e imprime el resultado devuelto en la consola

```asm
# Subrutina para calcular la suma de los
# n primeros numeros naturales
# El programa principal pide al usuario que introduzca n

	.text
	
	#-- Pedir al usuario n
	li a7, 5
	ecall    # ReadString
	
	#-- Calcular la suma
	jal sumar_n
	
	#-- Imprimir el resultado
	li a7, 1
	ecall  #-- PrintInt
	
	#-- Terminar
	li a7, 10
	ecall   # Exit
	
	
#------------------------------------------------	
#-- Subrutina: Suma de los n primeros numeros naturales
#-- Parametros de entrada:
#--   a0: n
#-- Valores de retorno:
#--   a0: Resultado
#------------------------------------------------
sumar_n:

	#-- Usamos el registro t0 para sumar
	#-- Inicialmente lo ponemos a cero
	mv t0, zero
	
	#-- Meter en t1 el parametro n
	#-- Es nuestro contador
	mv t1, a0
	
bucle:	
	#-- Cuando el numero de caracteres sea 0 se termina
	beq t1, zero, fin_suma
	
	#-- t0 = t0 + i
	add t0, t0, t1
	
	#-- Decrementar n
	addi t1,t1,-1
	b bucle

fin_suma:
	
	#-- Devolver el resultado
	mv a0, t0
	
	#-- Retorno de la subrutina
	ret
```

* **Ejecuta** el programa. **Estudia** su funcionamiento para asegurarte de que lo comprendes

## Convenio de uso de los registros

Los registros **NO PODEMOS** usarlos como queramos, porque hay unos convenios para que podamos reutilizar los programas. La violación de estos convenios se considera un **ERROR GRAVE**, y aunque el programa realice su función correctamente, sería incompatible con el código hecho por otros miembros del equipo

* Sólo se pueden **pasar parámetros** a nuestras subrutinas mediante los **registros a0-a7**. NUNCA lo haremos usando otros registros
* El paso de parámetros a las subrutinas se hace en orden: El primer argumento se pasa por a0, el segundo por a1, el tercero por a3, etc.
* Sólo se pueden **recibir valores de retorno** usando los **registros a0 y a1**
* Los valores de retorno se hacen en orden. Si la función tiene un único valor de retorno se devuelve por a0. Si tiene dos, el segundo por a1
* Los **registros s0-s11** son registros **estáticos**. Esto significa que NO se pueden modificar al llamar a una subrutina. Su valor, antes y depués de llamar a una subrutina tiene que ser el mismo (no puede cambiar)
* Los **registros del t0-t6** son **temporales**. Esto significa que tras la llamada a una subrutina debemos suponer que HAN CAMBIADO. O dicho de otra manera, si después de llamar a una subrutina usamos los registros temporales, es OBLIGATORIO inicializarlos con algún valor
* La misma regla anterior se aplica a los **registros a0-a7**: Se consideran temporales, aunque su uso está establecido para el paso de parámetros

## Actividades NO guiadas

En esta primera parte de las actividades NO guiadas, se partirá de los ejercicios realizados en la [práctica 3](https://github.com/myTeachingURJC/2018-19-LAB-AO/wiki/L6:-Pr%C3%A1ctica-3) y se **reharán** para **dividirlos** en dos partes: un **programa principal** y una **subrutina**. El programa principal deberá **invocar** a las subrutinas pasándole los parámetros adecuados, y recibir la respuesta

* **Guión práctica 4-1**: [practica4-1.pdf](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/guion/practica4-1.pdf)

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