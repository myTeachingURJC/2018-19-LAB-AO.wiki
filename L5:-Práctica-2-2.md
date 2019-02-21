![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L04/portada/Portada.png)

# Sesión Laboratorio 5: Práctica 2-2

* **Tiempo**: 2h
* **Fecha**: Viernes, 22-Febrero-2019
* **Objetivos de la sesión**:
  * Aprender más sobre el segmento de datos
  * Aprender a leer variables de memoria, y escribiras otra vez en memoria
  * Continuar con la práctica 2

## Contenido

* [Guión para el profesor](#gui%C3%B3n-para-el-profesor)
* [Segmento de datos](#segmento-de-datos)
  * [Ejemplo: Lectura de un dato en memoria](#ejemplo-lectura-de-un-dato-en-memoria)
* [Almacenamiento de variables](#almacenamiento-de-variables)
  * [Ejemplo: Almacenamento de dos palabras](#ejemplo-almacenamiento-de-dos-palabras)
  * [Ejemplo: Copia de un dato a otra posición de memoria](#ejemplo-copia-de-un-dato-a-otra-posici%C3%B3n)
  * [Almacenamiento de 4 medias palabras](#almacenamiento-de-4-medias-palabras)
  * [Copia de una media palabra](#copia-de-una-media-palabra)
  * [Almacenamiento de 8 bytes](#almacenamiento-de-8-bytes)
  * [Copia de bytes de una posición a otra](#copia-de-bytes-de-una-posici%C3%B3n-a-otra)
* [Alineamiento de palabras](#alineamiento-de-palabras)
  * [Solucionando problemas de alineamiento](#solucionando-problemas-de-alineamiento)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Guión para el profesor

* Segmento de datos
* Lectura de una palabra de memoria a registro
* Almacenamiento de dos palabras
* Copia de una palabra a otra posición
* Almacenamiento de medias palabras
* Copia de medias palabras
* Almacenamiento de bytes
* Copia de bytes
* Alineamiento de palabras
* Reserva de espacio con .space
* Soluciones al problema del alineamiento de palabras

## Segmento de datos

Los **datos** que usamos en nuestro programas, constantes y variables, se almacenan en el **segmento de datos**. En el RARs el segmento de datos se sitúa a continuación del segmento de código, y empieza en la **dirección 0x10010000**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-01.png)

Para indicarle al ensamblador que vamos a usar datos, utilizamos la **directiva .data**

### Ejemplo: Lectura de un dato en memoria

En este ejemplo situamos un dato de 32 bits (una palabra) en la memoria y lo **leemos** en el registro **t1**

```asm
# -- Ejemplo de lectura de una variable almacenada
# -- en la memoria

	.data
var1:	.word 0xCAFEBACA

	.text
	
	# -- Leer la variable de memoria
	la t0, var1     #  En t0 metemos la direccion de la variable
	lw t1, 0(t0)    # Acceder a esa direccion para leerla
	
	#--- Terminar
	li a7, 10
	ecall
```

El programa comienza con la **directiva .data**, para indicar que lo que viene a continuación son **datos**. El dato es la palabra 0xCAFEBACA, que se almacena en el **segmento de datos** con la directiva **.word**. A continuación comienza nuestro programa, que se sitúa en el **segmento de código** (y lo indicamos con la directiva .text)

La lectura se hace en dos fases. Primero cargamos en el **registro t0** la dirección de memoria donde se encuentra nuestro dato, usando la **pseudoinstrucción la** (load address). Referenciamos este valor haciendo uso de la **etiqueta var1:**

Luego cargamos el dato en el **registro t1** mediante la **instrucción lw** (load word). Finalmente terminamos, y le **devolvemos el control** al sistema operativo invocando el servicio 10

Al ejecutarlo, podemos ver en la derecha, donde están los registros, cómo efectivamente el **registro t1** contiene el valor **0xCAFEBACA**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-02.png)

## Almacenamiento de variables

Los datos se almacenan en el segmento de datos, unas a continuación de otras

### Ejemplo: Almacenamiento de dos palabras

En este ejemplo se han situado **dos palabras** en la memoria. El programa principal no hace nada, simplemente devuelve el control al Sistema operativo

```asm
# -- Ejemplo de almacenamiento de dos palabras
# -- en la memoria

	.data
var1:	.word 0xCAFEBACA
var2:   .word 0xFACEB00C

	.text
	#-- El programa principal
	#-- no hace nada
	
	#--- Terminar
	li a7, 10
	ecall
```

Ensamblamos el programa y echamos un vistazo al **segmento de datos**, que se encuentra en la ventana que pone **Data Segment**. Ahí vemos las dos palabras que hemos declarado: **0xCAFEBACA** y **0xFACEB00C**. Están almacenadas en las direcciones **0x10010000** y **0x10010004**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-03.png)

### Ejemplo: Copia de un dato a otra posición

Modificaremos el ejemplo anterior para **copiar** el valor de la variable **var1** y situarlo en la posición de var2 (machacando su valor)

```asm
#-- Ejemplo de copia de variables:
#-- la variable var1 se escribe sobre var2

	.data
var1:	.word 0xCAFEBACA
var2:   .word 0xFACEB00C

	.text
	
	# -- En t0 ponemos la direccion de la variable 1
	la t0, var1
	
	# -- Leemos la variable 1 en t1
	lw t1, 0(t0)
	
	# -- Escribimos la variable 1 sobre variable 2
	sw t1, 4(t0)
	
	#--- Terminar
	li a7, 10
	ecall
```

La instrucción para llevar una palabra desde un registro a la memoria es **st** (store word). En este ejemplo primero leemos var1 y lo llevamos al registro t1, como ya sabemos hacer. Luego desde t1 lo guardamos otra vez en memoria, pero esta vez en la dirección de memoria indicada por **t0 + 4**

Si nos fijamos en el **segmento de datos** antes y después de ejecutar el programa, vemos cómo efectivamente se copia **0xCAFEBACA** sobre el valor anterior: **0xFACEB00C**. Se muestra en esta animación:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-04.gif)
 
### Almacenamiento de 4 medias palabras

Con el RISCV también podemos trabajar con **números de 16 bits** (medias palabras). En este ejemplo se han almacenado **4 medias palabras** en el **segmento de datos**. El programa principal no hace nada. Obsevar el **orden en el que se han declarado**: 0xCAFE, 0xBACA, 0xFACE, 0xB00C. Definimos las medias palabras mediante la **directiva .half**

```asm
#-- Ejemplo de almacenamiento de 4 medias palabras
#-- (numeros de 16 bits)

	.data
var1:	.half 0xCAFE
var2:   .half 0xBACA
var3:	.half 0xFACE
var4:	.half 0xB00C

	.text
	
	#--- Terminar
	li a7, 10
	ecall
```

Lo **ensamblamos** y miramos el **segmento de datos** para ver cómo se han almacenado estos valores:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-05.png)

En esta tabla se muestra las **direcciones** en las que se encuentran almacenadas las medias palabras:

|  Direccion |  Valor |
|------------|--------|
|0x10010000  | 0xCAFE |
|0x10010002  | 0xBACA |
|0x10010004  | 0xFACE |
|0x10010006  | 0xB00C |

### Copia de una media palabra

En este ejemplo copiamos la variable 2 (media palabra) sobre la variable 4 (que es otra media palabra). Para leer medias palabras usamos la **instrucción lh*** (load half-word) y para almacenarlas en memoria **sh** (Sotre half-world)

```asm
#-- Ejemplo de copia de una media palabra a 
#-- otra posicion de memoria

	.data
var1:	.half 0xCAFE
var2:   .half 0xBACA
var3:	.half 0xFACE
var4:	.half 0xB00C

	.text
	
	# -- Leer la variable var 2
	la t0,var2
	lh t1, 0(t0)
	
	# -- Escribirla sobre la variable 4
	la t0, var4
	sh t1, 0(t0)
	
	#--- Terminar
	li a7, 10
	ecall
```

**Ensamblamos** y **ejecutamos** el programam. El **segmento de datos** queda así tras su ejecución:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-06.png)

En esta **animación** se muestra su **funcionamiento**:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-07.gif)

### Almacenamiento de 8 bytes

En este ejemplo se almacenas **8 varibles de un byte**. Los valores usados son: 0xCA, 0xFE, 0xBA, 0xCA, 0xFA, 0xCE, 0xB0, 0x0C. Para ello usamos la **directiva .byte**

```asm
#-- Almacenamiento de 8 variables de tipo byte
#-- en la memoria
	.data
var1:	.byte 0xCA
var2:   .byte 0xFE
var3:   .byte 0xBA
var4:   .byte 0xCA
var5:	.byte 0xFA
var6:   .byte 0xCE
var7:	.byte 0xB0
var8:   .byte 0x0C

	.text
	#--- Terminar
	li a7, 10
	ecall
	
```

Así es como queda el **segmento de datos**:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-08.png)

### Copia de bytes de una posición a otra

En este ejemplo copiamos la variable var1, que es un byte, sobre las variables 7 y 8 (que son también bytes). Para la lectura de un byte sobre un registro usamos la **instrucción lb** (load byte). Para la escritura en memoria de un byte, usamos la **instrucción sb**  (store byte)

```asm
#-- Copia de la variable 1 sobre las variables 7 y 8
	.data
var1:	.byte 0xCA
var2:   .byte 0xFE
var3:   .byte 0xBA
var4:   .byte 0xCA
var5:	.byte 0xFA
var6:   .byte 0xCE
var7:	.byte 0xB0
var8:   .byte 0x0C

	.text
	
	# -- Leer la variable var1
	la t0, var1
	lb t1, 0(t0)
	
	# -- Escribir en var7 y var7
	la t0, var7
	sb t1, 0(t0)  # var7 = var1
	sb t1, 1(t0)  # var8 = var1
	
	#--- Terminar
	li a7, 10
	ecall
```

El **segmento de datos** queda así tras su **ejecución**:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-09.png)

En esta **animación** se muestra el **funcionamiento**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/datos-10.gif)

## Alineamiento de palabras

En este ejemplo declaramos **2 variables**, una de 16 bits (media palabra) seguida de una palabra (de 32 bits). Las palabras se declaran usando la **directiva .space**, que lo que hace es que **reserva** los bytes de memoria indicados

```asm
#-- Prueba de alineamiento

	.data
	
	#-- Reservar espacio para una variable de 16 bits (2 bytes)
var1:	.space 2

	#-- Reservar espacio para una variable de 32 bites (4 bytes)
var2:   .space 4

	.text
	
	#-- Almacenar 0xCAFE en var2
	li t1, 0xCAFE #-- t1 = 0xCAFE
	la t0, var2   #-- Leer direccion de var2
	sw t1, 0(t0)  #-- Almacenar t1 en var2
	
	#--- Terminar
	li a7, 10
	ecall
```

Al **ensamblar** y **ejecutar**  este programa, obtenemos un **mensaje de error**:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/align-01.png)

El **mensaje de error** que aparece es el siguiente:

```
Error in /home/obijuan/develop/align-wrong.s line 16: 
Runtime exception at 0x00400010: 
Store address not aligned to word boundary 0x10010002
```
Nos está indicando que estamos intentando acceder a una **palabra** que se encuentra en la dirección **0x10010002**. PERO ESTO NO ES POSIBLE. Las palabras deben estar en **posiciones de memoria** que son **múltiplos de 4**. Si lo vemos en hexadecimal, sólo valdrían las direcciones que terminan en **0**, **4**, **8**, ó **c**

Si vemos la tabla de símbolos, comprobamos que efectivamente la variable var2 está en una posición **NO alineada**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/align-02.png)

### Solucionando problemas de alineamiento

Para solucionar los **problemas de alineamiento**, podemos hacer varias cosas

* **Solución 1**: Usar la **directiva .align 2**. Le informa al ensablador de que queremos que los datos situados a continuación estén alineados corectamente. El ensamblador se encarga de calcular las direciones correctas

```asm
#-- Prueba de alineamiento

	.data
	
	#-- Reservar espacio para una variable de 16 bits (2 bytes)
var1:	.space 2

	#-- Reservar espacio para una variable de 32 bites (4 bytes)
	.align 2
var2:   .space 4

	.text
	
	#-- Almacenar 0xCAFE en var2
	li t1, 0xCAFE #-- t1 = 0xCAFE
	la t0, var2   #-- Leer direccion de var2
	sw t1, 0(t0)  #-- Almacenar t1 en var2
	
	#--- Terminar
	li a7, 10
	ecall
```

Si **ensamblamos** este programa y miramos la **tabla de símbolos**, vemos que ahora la variable var2 está **bien alineada** (termina en un múltiplo de 4)

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L05/align-03.png)

* **Solución 2**: Usar la **directiva .word** para definir la palabra. El ensamblador automáticamente alinea correctamente los datos definidos como palabras

```asm
#-- Prueba de alineamiento

	.data
	
	#-- Reservar espacio para una variable de 16 bits (2 bytes)
var1:	.space 2

	#-- Definir una palabra
var2:   .word 0

	.text
	
	#-- Almacenar 0xCAFE en var2
	li t1, 0xCAFE #-- t1 = 0xCAFE
	la t0, var2   #-- Leer direccion de var2
	sw t1, 0(t0)  #-- Almacenar t1 en var2
	
	#--- Terminar
	li a7, 10
	ecall
```

La **tabla de símbolos** que se obtiene es exactamente la misma que en el caso anterior. La variable var2 se sitúa en la **dirección 0x10010004**

## Actividades NO guiadas

* Seguir con el guión de la práctica 2: [practica2.pdf](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L04/guion/practica2.pdf)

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