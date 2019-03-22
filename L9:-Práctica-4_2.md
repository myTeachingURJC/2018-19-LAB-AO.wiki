![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/portada/Portada.png)

# Sesión Laboratorio 9: Práctica 4-2

* **Tiempo**: 2h
* **Fecha**: Viernes, 22-Marzo-2019
* **Objetivos de la sesión**:
  * Aprender a crear programas con más de una **subrutina encadenada**
  * Entender el funcionamiento de la **pila**, tanto para almacenar las direcciones de retorno como para guardar los registros y preservar sus valores
  * Usar los **registros sp** y **fp**

## Contenido

* [Guión para el profesor](#gui%C3%B3n-para-el-profesor)
* [Introducción](#introducci%C3%B3n)
* [Subrutina en el nivel 2](#subrutina-en-el-nivel-2)
  * [Ejemplo 1: Probando la profundidad 2](#ejemplo-1-probando-la-profundidad-2)
* [La pila](#la-pila)
  * [Creación y liberación de la pila en las subrutinas](#creaci%C3%B3n-y-liberaci%C3%B3n-de-la-pila-en-las-subrutinas)
  * [Almacenamiento de la dirección de retorno](#almacenamiento-de-la-direcci%C3%B3n-de-retorno)
  * [Ejemplo 2: Solucionando el problema del ejemplo 1](#ejemplo-2-solucionando-el-problema-del-ejemplo-1)
  * [Respetando el convenio del uso de registros](#respetando-el-convenio-del-uso-de-registros)
  * [Almacenando registros en la pila](#almacenando-registros-en-la-pila)
  * [Ejemplo 3: Impriiendo líeas de dos longitudes](#ejemplo-3-imprimiendo-l%C3%ADneas-de-dos-longitudes)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Guión para el profesor

* Divide y vencerás. Subrutinas de varios niveles
* Ejemplo 1: dos niveles de encadenamiento. ¡No funciona!
* Ejecución paso a paso para comprender el problema
* La pila. Mapa de memoria
* Creación de la pila
* Almacenamiento de la dirección de retorno (ra). Offset 28
* Solucionando el problema del ejemplo 1
* Otro uso de la pila: Almacenamiento de registros
* Problema: Respetar el convenio de registros
* Almacenamiento en la pila. Registro fp
* Ejemplo 3: solución del problema


## Introducción

Ya sabemos **dividir** nuestros programas en **dos partes**: el **programa principal** y una **subrutina**, que podemos llamar tantas veces como queramos, y que nos **devolverá el control** al punto siguiente desde donde fue invocada

Para abordar **problemas más complejos**, nos gustaría poder **dividir la subrutina**, a su vez, en **más subrutinas**. Así, tenemos una serie de subrutinas encadenadas. Las subrutinas que se llaman desde el programa principal, son de **nivel 1**. Las que se llaman desde el nivel 1, son de nivel 2, y así sucecivamente

## Subrutina en el nivel 2

Supongamos que tenemos el **programa principal** (que está en el nivel de profundidad 0), y que llama a la subrutina 1 , de profundidad l (nivel 1). A su vez, esta llama a la subrutina 2, que está en el **nivel 2**, como se muestra en el dibujo:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/src/subrutina-1.svg?sanitize=true)

**Lo que queremos conseguir** es que se comporte como se ha indicado: que se llame a la subrutina de **nivel 1**, esta a la de **nivel 2** y cuando la termine que retorne de nuevo al **nivel 1**, y al finalizar la de nivel 1, que vuelva al **programa principal**

### Ejemplo 1: Probando la profundidad 2

En este ejemplo queremos **probar el funcionamiento** de **dos subrutinas encadenadas**, hasta el **nivel 2**. En el **programa principal** se imprime un mensaje y se llama a la subrutina de **nivel 1**. Después se imprime otro mensaje y se termina. Desde la **subrutina** del **nivel 1** se imprime otro mensaje, se llama a la **subrutina de nivel 2** y se retorna. En la **subrutina de nivel 2** se hace lo propio: se imprime otro mensaje y se retorna.

```asm
## Probando dos llamadas a subrutina encadenadas
## El programa principal llama a la subrutina 1 (Nivel 1)
## y esta a la subrutina 2 (Nivel 2) y luego se deberia
## retornar a la subrutina 1 y finalmete a la 2... PERO...
## En cada nivel se imprime un mensaje

	    .data
	
msg_main:   .asciz "Main(); Estamos en nivel 0\n"
msg_sub1:   .asciz "Sub1(): Estamos en nivel 1\n"
msg_sub2:   .asciz "Sub2(): Estamos en nivel 2\n"
msg_fin:    .asciz "Fin: Estamos en nivel 0\n"
		
	    .text
	    
	    #-- Imprimir mensaje
	    la a0, msg_main
	    li a7, 4
	    ecall  #-- PrintString
	    
	    #-- Llamar a la subrutina de NIVEL 1
	    jal sub1
	    
	    
	    #-- Imprimir mensaje fin
	    la a0, msg_fin
	    li a7, 4
	    ecall  #-- PrintString
	    
	    #-- Terminar
	    li a7, 10
	    ecall

	    
  
#-- Subrutina Nivel 1
sub1:	    la a0, msg_sub1
	    li a7, 4
	    ecall #-- PrintString
	    
	    #-- Llamar a la subrutina de Nivel 2
	    jal sub2
	    
	    ret
	    
#-- Subrutina Nivel 2
sub2:	    la a0, msg_sub2
	    li a7, 4
	    ecall #-- PrintString
	    ret	    
```

**Ejecutamos** este programa. En la **consola** veremos lo siguiente:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/nivel2-test-1.png)

Nos salen los **mensajes** de que se han alcanzado los **tres niveles**, pero **NO** aparece el mensaje final. Además, el programa no termina: se ha quedado en un bucle infinito. **¿Qué está pasando?**

Al **ejecutar paso a paso** el programa vemos que se queda en **bucle infinito** en la instrucción **ret** de la dirección **0x00400040**:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/nivel2-test-2.png)

En esta **animación** lo podemos ver

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/nivel2-test-3.gif)

El valor del **registro ra** es también de **0x00400040**. La instrucción ret realiza un salto a la dirección indicada por ra, es decir, otra vez a la instrucción ret. Por eso se queda en un bucle infinito

**¿Cuál es el problema?**. Al haber **2 subrutinas** encadenadas, necesitamos **recordar** la **dirección de retorno** de ambas. El procesador sólo nos soluciona el almacenamiento de una, en el **registro ra**. Necesitamos una **forma general** para **almacenar** las dirección de retorno: LA PILA (stack)

## La Pila

La **pila** es una **zona de memoria** disponible para asignar a las **subrutinas**. Cada subrutina tiene **su propia zona de pila** en exclusividad: una zona de memoria sólo para ella, para **almacenar** la **dirección de retorno** así como el contenido de los **registros** que se quieren preservar

La pila se sitúa en las **zonas altas** de la memoria y crece hacia las direcciones bajas. Su **tamaño es variable**. Inicialmente es de 0 palabras. Cada vez que una subrutina necesita la pila, crea su zona en ella, incrementando el tamaño. Al terminar de ejecutarse la subrutina se recupera el espacio. Este es el **mapa de memoria**:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/pila-01.png)

Para **gestionar** la pila se usa el **registro sp** (stack pointer, X2). NO SE PUEDE USAR PARA OTRA COSA. Su uso es exclusivo para la pila. El registro sp apunta siempre a la **cima** de la pila: su último elemento introducido

### Creación y liberación de la pila en las subrutinas

Cada vez que una **subrutina** necesita usar la pila, tiene que crearla. Esto lo hace **decrementando el registro sp** en el tamaño en bytes que se quiere para su pila. Típicamente el valor será de **32 bytes** (8 palabras). Es el que nosotros utilizaremos

Así, si hay varias **subrutinas encadenadas**, la pila **crecerá**. Cada zona de la pila es exclusiva de cada subrutina. En este dibujo se muestra el crecimiento de la pila cuando se han **encadenado N subrutinas**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/pila-02.png)

El **esquema de creación** de la pila será siempre el mismo, aunque el **tamaño** se puede variar: Se decrementa el registro sp al comenzar, y se vuelve a su valor original antes de retornar

```asm
#-- Comienzo de la subrutina
addi sp, sp, -32
.
.
. 
#-- Instrucciones de la subrutina
.
.
.
#-- Fin de la subrutina
addi sp, sp, 32
ret
```

### Almacenamiento de la dirección de retorno

Una vez creada la pila, lo primero que se hace es **almacenar el registro ra**, que contiene la **dirección de retorno** a la subrutina anterior. Este es el convenio empleado por el **compilador GCC**, del proyecto **GNU**, y es el que seguiremos nosotros. Antes de terminar la subrutina, se **recupera** este valor y se retorna. Así, el esquema de uso de la pila queda así:

```asm
#-- Comienzo subruina
addi sp, sp, -32
sw ra, 28(sp) #-- Guardar registro ra en la pila
.
#-- Instrucciones de la subrutina
.
#-- Fin de la subrutina
lw ra, 28(sp) #-- Recurperar el registro ra de la pila
addi sp, sp, 32
ret
```

Este es el **aspecto de la pila** de una subrutina de **nivel 1**: tiene espacio para guardar **8 palabras**. En la superior está almacenada la dirección de retorno (registro ra) y el **puntero de pila** apunta a la posición más baja

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/pila-03.png)

### Ejemplo 2: Solucionando el problema del ejemplo 1

Ahora ya podemos **solucionar el problema** que nos encontramos en el **ejemplo 1**, y encadenar así 2 subrutinas, aunque la solución es válida para N subrutinas. Lo que tenemos que hacer es **crear una pila** para la subrutina del **nivel 1**, para almacenar el **registro ra**.  NO es necesario crearla para la subritina de nivel 2, porque la dirección de retorno se guarda en ra (y al ho haber más llamadas, no se modifica este registro)

```asm
## Probando dos llamadas a subrutina encadenadas
## El programa principal llama a la subrutina 1 (Nivel 1)
## y esta a la subrutina 2 (Nivel 2) y luego se deberia
## retornar a la subrutina 1 y finalmete a la 2
## Esta version SÍ FUNCIONA

	    .data
	
msg_main:   .asciz "Main(); Estamos en nivel 0\n"
msg_sub1:   .asciz "Sub1(): Estamos en nivel 1\n"
msg_sub2:   .asciz "Sub2(): Estamos en nivel 2\n"
msg_fin:    .asciz "Fin: Estamos en nivel 0\n"
		
	    .text
	    
	    #-- Imprimir mensaje
	    la a0, msg_main
	    li a7, 4
	    ecall  #-- PrintString
	    
	    #-- Llamar a la subrutina de NIVEL 1
	    jal sub1
	    
	    
	    #-- Imprimir mensaje fin
	    la a0, msg_fin
	    li a7, 4
	    ecall  #-- PrintString
	    
	    #-- Terminar
	    li a7, 10
	    ecall

	    
  
#-- Subrutina Nivel 1
sub1:	
	    #-- Crear la pila
	    addi sp, sp, -32
	    
	    #-- Almacenar la direccion de retorno
	    sw ra, 28(sp)
	    
	    
	    la a0, msg_sub1
	    li a7, 4
	    ecall #-- PrintString
	    
	    #-- Llamar a la subrutina de Nivel 2
	    jal sub2
	    
	    #-- Recuperar la direccion de retorno
	    lw ra, 28(sp)
	    
	    #-- Recuperar la pila
	    addi sp, sp, 32
	    
	    #-- Retornar al programa principal
	    ret
	    
#-- Subrutina Nivel 2
sub2:	    la a0, msg_sub2
	    li a7, 4
	    ecall #-- PrintString
	    ret	    
```

**Ejecutamos** el programa. Ahora ya finaliza correctamente, e imprime los mensajes en la **consola**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/pila-04.png)

### Respetando el convenio del uso de registros

La otra función de la pila es **almacenar valores de los registros** para NO perderlos al llamar a una subrutina, y cumpliar así con el **convenio** de uso de los registros

Vamos a ver primero **cuál es el problema**, y luego mostramos la solución. Como ejemplo usaremos la subrutina **print_linea** que hicimos en la sesión pasada, que imprime en la consola **una línea de caracteres (#)** de longitud determinada por el **parámetro a0**

Queremos hacer una **subrutina** que imprima **dos líneas**, una del **doble** de longitud que la otra. La longitud de la corta se recibe como parámetro por **a0**, y se deberá llamar a **print_línea** para imprimir cada línea. El **esquema de esta subrutina** sería el siguiennte:

```asm
#--------------------------------------------------------
#-- Imprimir dos líneas, una de doble longitud que otra 
#-- Entradada:
#--   a0: Longitud de la linea corta
#--------------------------------------------------------
linea2:  

    #-- Llama a Print-linea para imprimir linea corta
    jal print_linea

    #-- Multiplicar a0 por 2

    jal print_linea

    #-- Retornar
```

Al realizar la primera llamada a la subrutina print_linea, **perdemos** los valores de los registros **a0-a7** (y todos los temporales **t0-t6**). En realidad NO se pierde, pero el convenio nos obliga a darlos por perdidos. Si queremomos usarlos tras la llamada a subrutina, tenemos que inicializarlos

Bien, podríamos pensar en solucionarlo guardando a0 en un **registro estático**, como por ejemplo s1:

```asm
linea2:  

    #-- Guardar a0 en el registro estático s1
    mv s1, a0

    #-- Llama a Print-linea para imprimir linea corta
    jal print_linea

   ...
```

Sin embargo... **¡El convenio lo prohibe!** ¡El valor de los registros estáticos s0-s7 tiene que preservarse en las llamadas a subrutina!. Si modificamos s1, lo estamos violando

**La solución es almacenar a0 en la pila**, llamar a print_línea, **recuperar a0 de la pila**, relializar las operaciones necesarias y llamar a print_linea otra vez

### Almacenando registros en la pila

Para **guardar elementos** en la pila usamos otro registro, denominado **frame pointer**: fp. En realidad, el frame pointer es el **registro s0**. Salvo el almacenamiento de la dirección de retorno, siempre usaremos **s0 para acceder a la pila** (Y para cumplir con el convenio, el propio registro s0 lo tendremos que guardar en la pila también, para preservar su valor)

Así, nuestras **pilas** siempre tendrán esta pinta:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/pila-05.png)

En las dos primeras posiciones se guardan los **registros ra** y **s0**, para preservar sus valores. El **frame pointer** (s0) se inicializará para apuntar al primer elemento. Cualquier acceso que hagamos a la pila lo haremos usando s0. La **plantilla** para el uso de la pila será la siguiente:

```asm
#-- Crear pila
addi sp, sp, -32
sw ra, 28(sp)  #-- Guardar direccion de retorno
sw s0, 24(sp)  #-- Guardar s0 (fp)
addi s0, sp, 28 #-- Inicializar fp

#-- Nuestra subrutina
							
	
#-- Recuperar la pila
lw ra, 28(sp) ##-- Recuperar ra
lw s0, 24(sp) ##-- Recuperar s0
addi sp,sp, 32
ret
```

### Ejemplo 3: Imprimiendo líneas de dos longitudes

Ahora ya podemos hacer el **programa** propuesto en los apartados anteriores. La subrutina para imprimir las dos líneas queda así:

```asm
#-----------------------------------------------------
#-- Subrutina: Imprimir dos lineas, una de long doble 
#-- Parametro de entrada:
#--   a0: Longitud de la primera linea
#-- Valores de retorno:
#--   Ninguno
#-----------------------------------------------------
linea2:
	#-- Crear pila
	addi sp, sp, -32
	sw ra, 28(sp)  #-- Guardar direccion de retorno
	sw s0, 24(sp)  #-- Guardar s0 (fp)
	addi s0, sp, 28 #-- Inicializar fp
							
	#-- Guardamos a0 en la pila
	sw a0, -20(s0)
	
	#-- Imprimir una linea
	jal print_linea
	
	#-- Recuperar a0 de la pila
	lw a0, -20(s0)
	add a0,a0,a0 #-- Multiplicar por 2
	   
	#-- Imprimir la segunda linea
	jal print_linea
	
	#-- Recuperar la pila
	lw ra, 28(sp) ##-- Recuperar ra
	lw s0, 24(sp) ##-- Recuperar s0
	addi sp,sp, 32
	ret
```

El valor de **a0** se puede guardar en cualquiera de las **posiciones libres** de la pila. Se ha elegido, por ejemplo, la posición de **offset -20** con respecto al fp (pero sería válida cualquier otra). El ejemplo completo es el siguiente:

```asm
# Subrutina para imprimir lineas en la consola
# de la longitud indicada
# El programa principal pide la longitud al usuario
# e imprime dos líneas

	.text

	li a0, 10
	jal linea2

	#-- Terminar
	li a7, 10
	ecall   # Exit
	
		
#-----------------------------------------------------
#-- Subrutina: Imprimir dos lineas, una de long doble 
#-- Parametro de entrada:
#--   a0: Longitud de la primera linea
#-- Valores de retorno:
#--   Ninguno
#-----------------------------------------------------
linea2:
	#-- Crear pila
	addi sp, sp, -32
	sw ra, 28(sp)  #-- Guardar direccion de retorno
	sw s0, 24(sp)  #-- Guardar s0 (fp)
	addi s0, sp, 28 #-- Inicializar fp
							
	#-- Guardamos a0 en la pila
	sw a0, -20(s0)
	
	#-- Imprimir una linea
	jal print_linea
	
	#-- Recuperar a0 de la pila
	lw a0, -20(s0)
	add a0,a0,a0 #-- Multiplicar por 2
	   
	#-- Imprimir la segunda linea
	jal print_linea
	
	#-- Recuperar la pila
	lw ra, 28(sp) ##-- Recuperar ra
	lw s0, 24(sp) ##-- Recuperar s0
	addi sp,sp, 32
	ret
	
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
Desde el **programa principal** se invoca a la subrutina **líneas**, de nivel 1, pasándole como argumento el valor **10** para que imprima dos lineas de longitudes 10 y 20. El **resultado** es el siguiente:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L09/pila-06.png)

## Actividades NO guiadas

Realizar los siguientes programas en ensamblador del RISC-V. En todos ellos deberá haber un **programa** principal y al menos **dos subrutinas** encadenadas

* **Programa 1**: El programa principal debe pedir al usuario una cadena de caracteres e invocar a la subrutina **calcular**. La cadena introducida por el usuario deberá ser de la forma <número>+<número>. Por ejemplo, el usuario tecleará "2+5". En esta primera versión, los números serán sólo de 1 dígito y su conversión a número entero se deberá realizar mediante otra subrutina que toma como parámetro el carácter y devuelve su número entero correspondiente.  La subrutina de calcular deberá obtener ambos números y sumarlos

* **Programa 2**: Ampliar la calculadora anterior para realizar las operaciones de resta (-) y multiplicación (*)

* **Programa 3**. Ampliar el programa anterior para que los números puedan ser de varios dígitos. Usar las funciona atoi desarrolladas en la práctica 4-1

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