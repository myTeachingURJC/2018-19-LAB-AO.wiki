![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/portada/Portada.png)

# Sesión Laboratorio 11: Práctica 5

* **Tiempo**: 2h
* **Fecha**: Viernes, 12-Abril-2019
* **Objetivos de la sesión**:
  * Aprender a manejar la memoria dinámica
  * Comprender el funcionamiento de las listas enlazadas

## Contenido

* [Introducción](#introducci%C3%B3n)
* [El montículo (heap)](#el-mont%C3%ADculo-heap)
* [Reserva dinámica de memoria](#reserva-din%C3%A1mica-de-memoria)
  * [Ejemplo 1: reserva de una palabra](#ejemplo-1-reserva-de-una-palabra)
  * [Ejemplo 2: Reserva de un bloque de 10 bytes](#ejemplo-2-reserva-de-dos-bloques-de-10-bytes)
* [Listas enlazadas](#listas-enlazadas)
  * [Lista de ejemplo](#lista-de-ejemplo)
  * [Creando un nodo](#creando-un-nodo)
  * [Creando la lista](#creando-la-lista)
  * [Recorriendo la lista](#recorriendo-la-lista)
    * [Recorriendo la lista de manera iterativa](#recorriendo-la-lista-de-manera-iterativa)
    * [Recorriendo la lista de manera recursiva](#recorriendo-la-lista-de-manera-recursiva)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introducción

Los programas utilizan **estructuras de datos** para implementar los **algoritmos** para realizan los cálculos. Mediante la **memoria dinámica** podemos crear estas estructuras, y hacer que vayan **creciendo dinámicamente**, según el programa lo vaya necesitando. Aprenderemos cómo utilizar la memoria dinámica en el RISC-V y veremos **ejemplos** de cómo implementar la estructura de datos más sencilla: la **lista enlazada**

## El montículo (Heap)

El **montículo** es la zona de la memoria destinada a la **reserva dinámica**. Es una zona que **crece hacia arriba** (hacia direcciones altas) y al igual que la pila, va variando su tamaño. El **mapa de memoria** que incluye todas las zonas que ya conocemos es este 

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/src/mapa-memoria.svg?sanitize=true)

El montículo, en el simulador RARs, se encuentra situado a partir de la dirección 0x1004000. Es una zona de memoria que **controla el sistema operativo**, y por tanto tenemos que usar una **llamada al sistema** para reservar la memoria dinámica que queramos usar

## Reserva dinámica de memoria

La **reserva de memoria** la realizamos invocando el **servio 9** del **sistema operativo**. Le pasamos como parámetro el **número de bytes** que queremos reservar, por **a0**, y devuelve la **dirección** de la zona asignada, también por a0

### Ejemplo 1: Reserva de una palabra

En nuestro primer **ejemplo** reservaremos una **palabra** (4 bytes) y almacenaremos el valor **0xCACABACA**. El programa es el siguiente:

```asm
#-- Ejemplo de memoria dinamica
	
	.text
	
	#-- Reservar una palabra de memoria (4 bytes)
	li a0, 4
	li a7, 9   #-- Sbrk
	ecall
	
	#-- En a0 tenemos la direccion asignada
	#-- Guardamos un valor en esa dirección
	li t0, 0xCACABACA
	sw t0, 0(a0)
	
	#-- Terminar
	li a7, 10
	ecall
```

Lo **ejecutamos** y observamos los **registros**. La dirección asignada la vemos en **a0**. Es la **0x10040000**, justamente la primer dirección del montículo. En la parte inferior, en la **ventana de visualización** de los datos seleccionamos el **Heap** y comprobamos que se ha almacenado en la primera posición el valor **0xCACABACA**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/dinamica-01.png)

### Ejemplo 2: Reserva de dos bloques de 10 bytes

Como segundo ejemplo, reservaremos **dos bloques de 10 bytes**, almacenaremos **dos palabras** en cada bloque y veremos cómo quedan en **memoria**

```asm
#-- Almacenar dos palabras en las primeras 
	#-- posiciones
	li t0, 0xCACABACA
	li t1, 0xCAFEB0B0
	sw t0, 0(a0)
	sw t1, 4(a0)
	
	#-- Reservar el segundo bloque de 10 bytes
	li a0, 10
	li a7, 9   #-- Sbrk
	ecall
	
	#-- Almacenar dos palabras en las primeras
	#-- posiciones
	li t0, 0xB0CAF0CA
	li t1, 0xDED0FE00
	sw t0, 0(a0)
	sw t1, 4(a0)
	
	#-- Terminar
	li a7, 10
	ecall
```

Lo **ejecutamos** y miramos lo que se ha almacenado en el **Heap**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/dinamica-02.png)

Observamos que **los bloques de la reserva están alineados**: es decir, que la primera palabra del segundo bloque empieza en una dirección **múltiplo de 4**

Así es como queda el **HEAP** al ejecutar el programa

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/src/heap-01.svg)

## Listas enlazadas

La **memoria dinámica** la usamos para construir **estructuras de datos**, cuyo **tamaño es variable** con la ejecución del programa. Ejemplo de estructuras de datos son las [listas](https://es.wikipedia.org/wiki/Lista_enlazada), [colas](https://es.wikipedia.org/wiki/Cola_(inform%C3%A1tica)), [pilas](https://es.wikipedia.org/wiki/Pila_(inform%C3%A1tica)), [árboles](https://es.wikipedia.org/wiki/%C3%81rbol_(inform%C3%A1tica)), etc.

Una de las **estructuras básicas** es la [lista enlazada](https://es.wikipedia.org/wiki/Lista_enlazada). Usaremos una **lista simplemente enlazada** para aprender cómo implementarla en el ensamblador del RISC-V. 

Los elementos de la lista se denominan **nodos** y en ellos hay un campo que **apunta** hacia otro nodo. Este es un ejemplo de una **representación** de una lista simplemente enlazada, de **3 nodos**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/src/Lista-01.svg?sanitize=true)

En todos los nodos hay un campo que contiene el **enlace al siguiente nodo**: es un **puntero**. Contiene la dirección de memoria en donde se encuentra almacenado el siguiente nodo. Un **valor de 0** (null) indica que es **el último**

### Lista de ejemplo

Como ejemplo vamos a trabajar con una lista en la que sus nodos ocupan **8 bytes**: dos palabras. Una es el **puntero** al siguiente elemento (next) y la otra contiene un **número entero** (value)

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/src/Lista-02.svg?sanitize=true)

### Creando un nodo

Empezamos creando la **subrutina node_create** para crear un nodo e inicializarlo. La subrutina recibe los valores de los campos value y next por los registros **a0** y **a1** respectivamente y reserva **8 bytes** de memoria. **Almacena** los valores de los campos y devuelve por **a0 **la dirección del nodo

En la subrutina se ha creado una **pila** para almacenar el **valor de a0** y no perderlo al realizar la llamada al sistema de reserva de memoria. Aunque sólo necesitamos la pila para almacenar ese valor, es común crear una pila completa: guardando ra y s0, aunque no es necesario

```asm
#-- Ejemplo de creacion de un nodo de la lista
	
	.text
	
#----------------------------
#-- Programa principal
#----------------------------	
main:	
	
	# -- Crear el primer nodo de la lista
	li a0, 0xCACABACA
	mv a1, zero  #-- Next = 0
	jal node_create 
	
	#-- En s0 almacenamos la cabeza de la lista
	mv s0, a0
	
	#-- Terminar
	li a7, 10
	ecall  #-- Exit
	

#--------------------------------------------------
#-- Crear un nodo de la lista
#-- e inicializarlo con un valor 
#-- ENTRADAS:
#--   a0: Numero entero a almacenar en el nodo
#--   a1: Puntero al siguiente elemento
#-- DEVUELVE:
#--   a0: Direccion del nodo creado
#--------------------------------------------------
#-- Estructura del nodo
#--  offset 0:  Next
#--  offset 4:  Valor
#---------------------------------------------------
node_create:
	
	#-- Crear la pila para almacenar a0
	#-- Aunque no es necesario, creamos la pila con la
	#-- estructura habitual: guardando ra y s0
	addi sp, sp, -32
	sw ra, 28(sp)
	sw s0, 24(sp)
	addi s0, sp, 28
	
	#-- Almacenar a0 en la pila
	sw a0, -20(s0)
	
	#-- Reservar 8 bytes de memoria dinamica (2 bytes)
	li a0, 8  #-- Bytes a reservar
	li a7, 9
	ecall
	
	#-- a0 contiene la direccion del nuevo nodo creado
	
	#-- Recuperar valor de inicializacion de la pila
	lw t0, -20(s0)
	
	#-- a0 contiene la direccion del nodo reservado
	#-- Inicializar next
	sw a1, 0(a0)
	
	#-- Almacenar el valor en el nodo creado
	sw t0, 4(a0)
	
	#-- Recperar la pila
	lw ra,28(sp)
	lw s0,24(sp)
	addi sp, sp, 32
	ret
```

En el **programa principal** creamos un nodo con el valor **0xCACABACA**. Lo **ejecutamos** y echamos un vistazo al **Heap**. Efectivamente ahí vemos los datos almacenados en el nodo

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/list-01.png)

### Creando la lista

Para **crear la lista** pediremos números al usuario por la consola y se irán añadiendo por la **cabeza** de la lista. Cuando el usuario introduzca el **número 0** se terminará. Usaremos el registro **s0**, en el programa princpal, para **apuntar** a la **cabeza de la lista**, que contiene el último elemento introducido

Para **añadir un número a la lista** sólo hay que **crear un nodo nuevo**, pasando como argumentos el **número** introducido por el usuario y el puntero a la **cabeza de la lista**. De esta forma, el campo next apuntará al siguiente nodo. La dirección del nodo creado será la **nueva cabeza** de la lista, y la guardaremos en **s0**

En este **dibujo** se muestra gráficamente el proceso de **introducir** los dos primeros nodos

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/src/Lista-03.svg)

El **código** es el siguiente:

```asm
#-- Ejemplo de creacion de una lista
	
	.text
	
#----------------------------
#-- Programa principal
#----------------------------	
main:	

	#-- En s0 guardamos la cabeza de la lista
	#-- Inicialmente es null (s0 = 0)
	mv s0, zero


loop:
	#-- Pedir al usuario un elemento de la lista
	#-- Si se introduce el valor 0 se termina
	li a7, 5
	ecall #-- ReadInt
	
	#-- Si es el valor 0 se termina
	beq a0, zero, fin
	
	# -- Crear el nodo de la lista
	# -- a0: valor introducido por el usuario
	# -- a1: puntero al siguiente elemento
	mv a1, s0
	jal node_create 
	
	#-- Actualizar la cabeza: s0 apunta siempre al ultimo
	#-- elemento introducido
	mv s0, a0
	
	#-- Repetir
	b loop
	
fin:	
	
	#-- Terminar
	li a7, 10
	ecall  #-- Exit
	

#--------------------------------------------------
#-- Crear un nodo de la lista
#-- e inicializarlo con un valor 
#-- ENTRADAS:
#--   a0: Numero entero a almacenar en el nodo
#--   a1: Puntero al siguiente elemento
#-- DEVUELVE:
#--   a0: Direccion del nodo creado
#--------------------------------------------------
#-- Estructura del nodo
#--  offset 0:  Next
#--  offset 4:  Valor
#---------------------------------------------------
node_create:
	
	#-- Crear la pila para almacenar a0
	#-- Aunque no es necesario, creamos la pila con la
	#-- estructura habitual: guardando ra y s0
	addi sp, sp, -32
	sw ra, 28(sp)
	sw s0, 24(sp)
	addi s0, sp, 28
	
	#-- Almacenar a0 en la pila
	sw a0, -20(s0)
	
	#-- Reservar 8 bytes de memoria dinamica (2 bytes)
	li a0, 8  #-- Bytes a reservar
	li a7, 9
	ecall
	
	#-- a0 contiene la direccion del nuevo nodo creado
	
	#-- Recuperar valor de inicializacion de la pila
	lw t0, -20(s0)
	
	#-- a0 contiene la direccion del nodo reservado
	#-- Inicializar next
	sw a1, 0(a0)
	
	#-- Almacenar el valor en el nodo creado
	sw t0, 4(a0)
	
	#-- Recperar la pila
	lw ra,28(sp)
	lw s0,24(sp)
	addi sp, sp, 32
	ret
```

Lo **ejecutamos**. Introducimos los valores de prueba 1, 2 y 3, y un 0 al final para terminar. Veremos los tres nodos en el HEAP:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/list-02.png)

En este dibujo se muestra el **Heap**, y cómo la lista creada está mapeada en él

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/src/Lista-04.svg)

### Recorriendo la lista

Una vez que la lista está creada, la siguiete operación es **recorrerla**, por ejemplo para imprimir los valores en la consola. Veremos ejemplos de cómo imprimir la lista de dos formas: iterativa y recursiva

Implementaremos la subrutina **print_list**, que recibe como parámetro por **a0** la dirección de la **lista a imprimir**, y **NO** devuelve ningún valor de retorno. 

#### Recorriendo la lista de manera iterativa

Para recorrer la lista de forma **iterativa**, hacemos un bucle que vaya actualizando el valor de a0, para ir apuntando a los siguientes nodos. Sólo hay que dar el valor del campo **next a a0** en cada iteración. Esta subrutina **no necesita pila**, ya que no se realiza ninguna llamada a otras subrutinas, ni tampoco es preciso preservar ningún valor de registros en ella

```asm
print_list:

	#-- Si la lista es null, se termina
	beq a0, zero, fin_print
	
	#-- Preservar a0 en t0
	mv t0, a0
	
	#-- Imprimir el valor del nodo actual
	lw a0, 4(a0) #-- a0 = value
	li a7, 1
	ecall    #-- PrintInt
	
	#-- Imprimir un espacio para separar los valores
	li a0, ' '
	li a7, 11
	ecall  #-- PrintChar
	
	
	#-- Apuntar al siguiente nodo
	mv a0, t0
	lw a0, 0(a0)  #-- a0 = next
	b print_list
	
fin_print:
	ret
```

El **programa completo** está aquí: [list-03.s](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/examples/list-03.s)

Lo **ejecutamos**. Esta es la salida cuando introducimos los valores 1,2,3 desde la consola (y 0 al final). Por la manera en que se ha creado la lista, y cómo se recorre, los números se imprimen en **orden inverso** a como han sido introducidos

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/list-03.png)

#### Recorriendo la lista de manera recursiva

Para **recorrer** la lista de forma **recursiva** sí necesitamos **la pila**, para ir almacenando los valores de la dirección de retorno. El **código** es el siguiente:

```asm
#--------------------------------------------
#-- Impriimir la lista
#-- La lista se recorre de manera RECURSIVA
#-- ENTRADAS:
#--   a0: Puntero a la cabeza de la lista
#-- DEVUELVE:
#--   nada
#--------------------------------------------
print_list:

	#-- Si la lista No es Null procesarla
	bne a0, zero, print_list_recur
	
	#-- La lista es null: terminar
	ret

print_list_recur:
	#-- Crear la pila
	addi sp, sp, -32
	sw ra, 28(sp)
	sw s0, 24(sp)
	addi s0, sp, 28
				
	#-- Preservar a0 en t0
	mv t0, a0
	
	#-- Imprimir el valor del nodo actual
	lw a0, 4(a0) #-- a0 = value
	li a7, 1
	ecall    #-- PrintInt
	
	#-- Imprimir un espacio para separar los valores
	li a0, ' '
	li a7, 11
	ecall  #-- PrintChar
	
	#-- Meter en a0 la direccion del siguiente nodo
	mv a0, t0
	lw a0, 0(a0)  #-- a0 = next
	
	#-- Imprimir esa lista
	jal print_list
	
	#-- Recuperar la pila
	lw ra, 28(sp)
	lw s0, 24(sp)
	addi sp, sp, 32
	ret
```

El **programa completo** está aquí: [list-04.s](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L11/examples/list-04.s)

La salida es la misma que en el caso anterior

## Actividades NO guiadas

* Se propone como **ejercicio** modificar la subrutina que recorre la lista de manera **recursiva** para que los valores de los números se impriman en el **mismo orden** en el que se ha creado la lista. Es decir, que si introducimos los valores 1,2,3,0, en la consola debe aparecer: 1 2 3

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