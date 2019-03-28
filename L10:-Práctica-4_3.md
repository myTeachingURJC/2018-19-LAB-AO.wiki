![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L08/portada/Portada.png)

# Sesión Laboratorio 10: Práctica 4-3

* **Tiempo**: 2h
* **Fecha**: Viernes, 05-Abril-2019
* **Objetivos de la sesión**:
  * Aprender a hacer subrutinas recursivas en ensamblador
  * Terminar los ejercicios pendientes de la práctica 4

## Contenido

* [Guión para el profesor](#gui%C3%B3n-para-el-profesor)
* [Introducción](#introducci%C3%B3n)
* [Factorial de 3 con subrutinas encadenadas](#factorial-de-3-con-subrutinas-encadenadas)
* [Factorial de 3 con subrutina recursiva](#factorial-de-3-con-subrutina-recursiva)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Guión para el profesor

* TODO

## Introducción

Las [funciones recursivas](https://es.wikipedia.org/wiki/Funci%C3%B3n_recursiva) son las que se llaman a sí mismas para realizar un cálculo. El ejemplo clásico es el cálculo del **factorial** de un número. Si **fact(n)** es la función que calcula el factorial del número n, sabemos que esta función se define de esta forma:

```
fact(n) = n * fact(n-1), con n<=0 y fact(0) = 1
```

Estas funciones las implementamos en el RISC-V usando **subrutinas**. Son un caso particular de las **subrutinas encadenadas** que vimos en la sesión anterior, por lo que tendremos que usar la **pila** para guardar las **direcciones de retorno** y los **registros** que se pasan como argumentos

## Factorial de 3 con subrutinas encadenadas

Antes de aprender a hacer **subrutinas recursivas** en ensamblador vamor a hacer un ejemplo del **cálculo del factorial de 3** usando **subrutinas encadenadas**. Para calcular el **factorial de 3**, necesitamos una subrutina que calcule el **factorial de 2**. Para calcular el factorial de 2, necesitamos otra que calcule el **factorial de 1**. Por último, para calcular el factorial de 1 necesitamos una que calcule el **factorial de 0**

Vamos a empezar por la que calcula el **factorial 0**. La llamamos **fact0**. Y es muy sencilla. Es una subrutina que sólo tiene que devolver el **valor 1**, porque el **factorial de 0 es 1**

```asm
# Subrutina para calcular el factorial de 0

	.text
	
	#-- Llamar a la subrutina de calculo
	#-- del factorial de 0
	jal fact0
	
	#-- El resultado se devuelve por a0
	#-- Lo imprimimos por la consola
	li a7, 1
	ecall   # PrintInt
	
	#-- Terminar
	li a7, 10
	ecall
	
#----------------------------------------------
#-- Subrutina para calcular el factorial de 0
#-- Entradas: NINGUNA
#-- Devuelve: 1
#---------------------------------------------
fact0:  li a0, 1
	ret
```

Ahora, a partir de fact0, ya podemos calcular el **factorial de 1** como: 1 * fact0. La subrutina para hacer este cálculo la llamamos **fact1**. Ahora, como hay que realizar un salto a la subrutina fact0, es necesario **crear la pila** para almacenar la **dirección de retorno**. El frame pointer (s0) no lo estamos usando y no sería necesario guardarlo en la pila, sin embargo lo haremos porque más adelante lo necesitaremos

```asm
# Programa para calcular el factorial de 1,
# llamando a la subrutina fact0

	.text
	
	#-- Llamar a la subrutina de calculo
	#-- del factorial de 1
	jal fact1
	
	#-- El resultado se devuelve por a0
	#-- Lo imprimimos por la consola
	li a7, 1
	ecall   # PrintInt
	
	#-- Terminar
	li a7, 10
	ecall

#---------------------------------------------
#-- Subrutina para calcular el factorial de 1
#-- Entradas: NINGUNA
#-- Devuelve: a0 = 1 * fact0
#----------------------------------------------
fact1:  #-- Como vamos a llamar a una subrutina, 
        #-- hay que almacenar la direccion de retorno
        #-- en la pila
        addi sp, sp, -32
        sw ra, 28(sp)
        sw s0, 24(sp)
        addi s0, sp, 28
        
        #----- Calcular el factorial: 1 * fact0
        
        #-- Calcular el factorial de 0
        jal fact0
        
        #-- Multiplcar por 1 (no hace falta)
      
        #-- Recuparar pila y retornar  
        lw ra, 28(sp)
        lw s0, 24(sp)
        addi sp, sp, 32
        ret	
			
#----------------------------------------------
#-- Subrutina para calcular el factorial de 0
#-- Entradas: NINGUNA
#-- Devuelve: a0 = 1
#---------------------------------------------
fact0:  li a0, 1
	ret
```

Esto lo repetimos. Para calcular el **factorial de 2** definimos la subrutina **fact2** que realiza la operación **2 * fact1**

```asm
#---------------------------------------------
#-- Subrutina para calcular el factorial de 2
#-- Entradas: NINGUNA
#-- Devuelve: a0 = 2 * fact1
#----------------------------------------------
fact2:  #-- Como vamos a llamar a una subrutina, 
        #-- hay que almacenar la direccion de retorno
        #-- en la pila
        addi sp, sp, -32
        sw ra, 28(sp)
        sw s0, 24(sp)
        addi s0, sp, 28
        
        #----- Calcular el factorial: 2 * fact1
        
        #-- Calcular el factorial de 1
        jal fact1
        
        #----- Multiplcar por 2
        #- a0 = a0 * 2
        li t0, 2
        mul a0, a0, t0
      
        #-- Recuparar pila y retornar  
        lw ra, 28(sp)
        lw s0, 24(sp)
        addi sp, sp, 32
        ret	
```

Y por último, para calcular el **factorial de 3**, definimos la **subrutina fact3** que hace el cálculo **3 * fact2**

```asm
#---------------------------------------------
#-- Subrutina para calcular el factorial de 3
#-- Entradas: NINGUNA
#-- Devuelve: a0 = 3 * fact2
#----------------------------------------------
fact3:  #-- Como vamos a llamar a una subrutina, 
        #-- hay que almacenar la direccion de retorno
        #-- en la pila
        addi sp, sp, -32
        sw ra, 28(sp)
        sw s0, 24(sp)
        addi s0, sp, 28
        
        #----- Calcular el factorial: 3 * fact2
        
        #-- Calcular el factorial de 2
        jal fact2
        
        #----- Multiplcar por 3
        #- a0 = a0 * 3
        li t0, 3
        mul a0, a0, t0
      
        #-- Recuparar pila y retornar  
        lw ra, 28(sp)
        lw s0, 24(sp)
        addi sp, sp, 32
        ret	
```

Por último juntamos **todas las subrutinas** e invocamos a **fact3** desde el **programa principal**, para calcular el **factorial de 3**

```asm
# Programa para calcular el factorial de 3,
# llamando a la subrutina fact3

	.text
	
	#-- Llamar a la subrutina de calculo
	#-- del factorial de 3
	jal fact3
	
	#-- El resultado se devuelve por a0
	#-- Lo imprimimos por la consola
	li a7, 1
	ecall   # PrintInt
	
	#-- Terminar
	li a7, 10
	ecall

#---------------------------------------------
#-- Subrutina para calcular el factorial de 3
#-- Entradas: NINGUNA
#-- Devuelve: a0 = 3 * fact2
#----------------------------------------------
fact3:  #-- Como vamos a llamar a una subrutina, 
        #-- hay que almacenar la direccion de retorno
        #-- en la pila
        addi sp, sp, -32
        sw ra, 28(sp)
        sw s0, 24(sp)
        addi s0, sp, 28
        
        #----- Calcular el factorial: 3 * fact2
        
        #-- Calcular el factorial de 2
        jal fact2
        
        #----- Multiplcar por 3
        #- a0 = a0 * 3
        li t0, 3
        mul a0, a0, t0
      
        #-- Recuparar pila y retornar  
        lw ra, 28(sp)
        lw s0, 24(sp)
        addi sp, sp, 32
        ret	




#---------------------------------------------
#-- Subrutina para calcular el factorial de 2
#-- Entradas: NINGUNA
#-- Devuelve: a0 = 2 * fact1
#----------------------------------------------
fact2:  #-- Como vamos a llamar a una subrutina, 
        #-- hay que almacenar la direccion de retorno
        #-- en la pila
        addi sp, sp, -32
        sw ra, 28(sp)
        sw s0, 24(sp)
        addi s0, sp, 28
        
        #----- Calcular el factorial: 2 * fact1
        
        #-- Calcular el factorial de 1
        jal fact1
        
        #----- Multiplcar por 2
        #- a0 = a0 * 2
        li t0, 2
        mul a0, a0, t0
      
        #-- Recuparar pila y retornar  
        lw ra, 28(sp)
        lw s0, 24(sp)
        addi sp, sp, 32
        ret	

#---------------------------------------------
#-- Subrutina para calcular el factorial de 1
#-- Entradas: NINGUNA
#-- Devuelve: a0 = 1 * fact0
#----------------------------------------------
fact1:  #-- Como vamos a llamar a una subrutina, 
        #-- hay que almacenar la direccion de retorno
        #-- en la pila
        addi sp, sp, -32
        sw ra, 28(sp)
        sw s0, 24(sp)
        addi s0, sp, 28
        
        #----- Calcular el factorial: 1 * fact0
        
        #-- Calcular el factorial de 0
        jal fact0
        
        #-- Multiplcar por 1 (no hace falta)
      
        #-- Recuparar pila y retornar  
        lw ra, 28(sp)
        lw s0, 24(sp)
        addi sp, sp, 32
        ret	
			
#----------------------------------------------
#-- Subrutina para calcular el factorial de 0
#-- Entradas: NINGUNA
#-- Devuelve: a0 = 1
#---------------------------------------------
fact0:  li a0, 1
	ret
```

Para calcular el factorial de 3 tenemos **4 subrutinas encadenadas** (4 niveles de profundidad): fact3, fact2, fact1 y fact0. Su representación en memoria sería la siguiente: 

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L10/src/recur-1.svg?sanitize=true)

Al **ejecutar** el programa se imprime el resultado correcto: **6**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L10/recur-01.png)

## Factorial de 3 con subrutina recursiva

El cálculo anterior lo podemos simplificar mucho usando una **subrutina recursiva**. Para calcular el factorial de 3 llamamos a la **subrutina fact** pasándole como argumento el número 3 (por a0). La subrutina fact realiza el cálculo 3 * fact(2), llamando otra vez a la propia subrutina fact (Es decir, se llama a sí misma). Aunque el código se reduce y ocupa menos espacio en memoria, sigue habiedo 4 niveles de profundidad, y la pila crecerá igual que en el caso anterior

Para respectar **el convenio de llamada a subrutina**, y no perder los valores pasados como argumentos en el **registro a0**, antes de realizar la nueva llamada a **fact** es necesario guardar a0 en la pila.  Una vez que se retorna de la subrutina se recupera el valor de a0 y se realiza la multiplicación. El **código** es el siguiente:

```asm
# Programa para calcular el factorial de 3,
# usando una subrutina recursiva

	.text
	
	#-- fact(3)
	li a0, 3
	jal fact
	
	#-- El resultado se devuelve por a0
	#-- Lo imprimimos por la consola
	li a7, 1
	ecall   # PrintInt
	
	#-- Terminar
	li a7, 10
	ecall

#---------------------------------------------
#-- Subrutina para calcular el factorial de un
#-- numero n pasado como parametro
#-- Entradas: a0: numero n a calcular el factorial
#-- Devuelve: a0: El factorial de n
#-- El factorial se calcula de forma recursiva:
#--   fact(n) = n * fact(n-1)
#----------------------------------------------
fact:   
	#-- Primero comprobamos la condicion de terminacion
	#-- Si n es 0, devolvemos 1 y retornamos
	#-- Como hay más llamadas a subrutinas no es
	#-- necesario crear la pila
	
	bne a0, zero, factorial_rec
	
	#-- n es 0
	#-- El factorial de 0 es 1. Lo devolvemos
	li a0, 1
	ret
	
factorial_rec:
	
        #-- Como vamos a llamar a una subrutina, 
        #-- hay que almacenar la direccion de retorno
        #-- en la pila
        addi sp, sp, -32
        sw ra, 28(sp)
        sw s0, 24(sp)
        addi s0, sp, 28
        
        #----- Calcular el factorial: n * fact(n-1)
        
        #-- Como hay que llamar a una subrutina, perderemos
        #-- el valor que hay en a0
        #-- Lo guardamos en la pila
        sw a0, -20(s0)
        
        #-- a0 = n - 1
        addi a0, a0, -1
        
        #-- Calcular fact(n-1)
        jal fact
        
        #----- Multiplcar por n
        #-- Recuperar n de la pila
        lw t0, -20(s0)
         
        #- a0 = n * fact(n-1)
        mul a0, a0, t0
      
        #-- Recuparar pila y retornar  
        lw ra, 28(sp)
        lw s0, 24(sp)
        addi sp, sp, 32
        ret	
```

El aspecto de la **pila**, cuando se alcanza el **nivel de profundidad 4** se muestra en este dibujo:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L10/src/recur-2.svg?sanitize=true)

Aunque es una única subrutina y el código se comparte, cada vez que se realiza una llamada a sí misma es equivalente a la llamada a otra subrutina. Cada nivel tiene la información guardada en su **propia pila**, que nadie modifica

Con esta rutina ya podemos calcular el **factorial de cualquier número** pasado como parámetro

## Actividades NO guiadas

* **Guión** de la práctica 4-3: [practica4-3.pdf](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L10/guion/practica4-3.pdf)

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