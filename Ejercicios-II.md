![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/Ejercicios/portada/Portada.png)

# Solución al examen de prácticas de Abril-2019

El examen de prácticas fue el 26-Abril-2019. Aquí está disponible el enunciado y las soluciones

## Contenido

* [Enunciado](#enunciado)
  * [Enunciado en PDF](#enunciado-en-pdf)
  * [Enunciado en la wiki](#enunciado-en-la-wiki)
* [Solución](#soluci%C3%B3n)
* [Solución (con explicaciones)](#soluci%C3%B3n-con-explicaciones)
  * [Apartado 1: swap.asm](#apartado-1-swapasm)
  * [Apartado 2: reverse.asm](#apartado-2-reverseasm)
  * [Apartado 3](#apartado-3)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Enunciado

* **IMPORTANTE**: El enunciado de un examen se consideran las **especificaciones** de un mini-proyecto a realizar. En ingeniería partimos siempre de unas especificaciones, y a partir de ellas tenemos que solucionar un problema. Si se implementa otra cosa diferente a lo indicado en estas especificaciones, **tu solución NO es válida**. Por eso siempre es muy importante dedicar tiempo a entender bien el enunciado, y asegurarse de que cumplimos con las restricciones impuestas en él

### Enunciado en PDF
 
* [Examen-abril-2019.pdf](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/Ejercicios-II/enunciados/Enunciado-abril-2019-v3.pdf)

### Enunciado en la wiki

**AVISO**: Asegúrate que tus programas **cumplen** con los siguientes criterios. Si no se
cumple alguno de ellos la **nota máxima** de tu examen será de **2 puntos**
* **Cumplimiento de especificaciones**: Se deben cumplir las especificaciones indicadas en el enunciado: nombre de funcioens, nombres de archivos, funcionalidad, etc. Comprúebalo antes de entregar el examen
* **Respetar el convenio**. Resuelve las preguntas **sin violar** el convenio del uso de registros
* **Sin errores en tiempo de ejecución** (*Runtime errors*). Tus programas no deben generar excepciones al ejecutarse

Programar una función para el RISC-V para poner del revés una cadena de texto almacenada en memoria: void **reverse**(char *pstr). Esta función tiene un único parámetro de entrada: la dirección de memoria donde comienza la cadena. Así, si la cadena es "*Winter is Coming...*", tras invocar a esta función su contenido quedará sustituido por "*...gnimoC si retniW*"

La función **reverse** debe llamar en algún momento a la función *void* **swap**(char *pa, char *pb), que intercambia el contenido de dos posiciones de memoria, cuyas direcciones se pasan como argumentos

El **programa principal** llama a la función reverse pasándole la dirección de la cadena "*Winter is Coming..." (declarada en tiempo de compilación), imprime la cadena invertida en la consola y termina 

**Se pide:**

1. (Obligatorio) Crear el fichero **swap.asm** con la implementación de la función swap y un programa principal de prueba, que permita comprobar ue está funcionando correctamente (3 puntos)

2. (Obligatorio) Crear el fichero **reverse.asm** con la implementación de la función reverse, usando un algoritmo iterativo, y el programa principal de prueba indicado en el enunciado. Recuerda que la función reverse debe llamar a swap (cópiala del fichero swap.asm a reverse.asm) (6 Puntos)

3. (Opcional) Modificar el programa principal de reverse.asm para que llame a la función reverse pasándole como argumento la dirección de una cadena que introduce el usuario en tiempo de ejecución (1 punto)

## Solución

* **Apartado 1**: [swap.asm](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/Ejercicios-II/soluciones/swap.asm)
* **Apartado 2**: [reverse.asm](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/Ejercicios-II/soluciones/reverse.asm)
* **Apartado 3**: [reverse2.asm](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/Ejercicios-II/soluciones/reverse2.asm)

## Solución (con explicaciones)

Lo primero que hacemos siempre, antes de escribir código, es **pensar**. Hay que leer bien el enunciado, y asegurarnos de que entendemos perfectamente lo que me están pidiendo. Hay que decicarle tiempo a esta tarea

### Apartado 1: swap.asm

Me piden que implemente la función **void swap(char *pa, char *pb)**. Me la están dando en notación de **lenguaje C**, para que no haya ambigüedad. Somos ingenieros, por lo que las cosas tienen que estar muy bien especificadas

Dedicamos tiempo a estudiar la **especificación** de esta función, para entenderla bien, antes de implementarla. Tiene **2 argumentos de entrada**, que se han llamado pa y pb. Son **punteros a carácter**. Esto significa que lo que se pasan son dos **direcciones de memoria**. Son las direcciones de memoria de los caracteres que queremos intercambiar. La función de swap NO devuelve ningún argumento de salida

¿Cómo implementamos funciones en el RISC-V? Las funciones las implementamos como **subrutinas**. Tenemos que hacer la **subrutina swap**, que intercambia el contenido de dos posiciones de memoria que se pasan como argumentos. **El convenio** nos impone cómo se debe realizar el **paso de parámetros**: el **primer** argumento siempre por **a0** y el **segundo** por **a1**. ¡Y ya está!. Si usamos otros registros estamos violando el convenio

Con esta información ya podemos escribir **el borrador** de la subrutina de swap. Usamos **comentarios** para describir todo lo que sabemos sobre swap, y así no violar ni el convenio ni incumplir especificaciones

```asm
#-----------------------
#-- Subrutinna SWAP
#-- Intercambia los contenidos de las posiciones de memoria pasadas
#-- Entradas:
#--  a0:  Puntero posicion de memoria
#--  a1:  Puntero a otra posicion de memoria
#-- Devuelve: nada
#-----------------------------
swap:
	#-- Implementar la subrutina (por hacer)

        #-- Código de la subrutina...

        #-- Devolver el control al programa principal
	ret

```

Pero antes de implementarla... vamos a dejar hecho el **programa principal** para probarla. Vamos a suponer que ya tenemos la función implementada, y que funciona. ¿Cómo la probamos?. Este proceso nos ayudará a entender qué es lo que hace

El enunciado **NO** nos dice cómo debe ser este programa principal, así que podemos hacerlo como queramos. Elegimos la opción más sencilla: Vamos a almacenar una **cadena de 2 caracteres**, y pasaremos a la función de swap las direcciones de sus dos caracteres. Después de llamar a swap, podemos comprobar si han cambiado sus posiciones simplemente imprimiendo la cadena resultante en la consola

La cadena la definimos dentro del **segmento de datos**, usando la directiva **asciz**. Hay que usar una etiqueta para identificarla. Por ejemplo *test*

```asm
      .data
test  .asciz "AB"
```

Nuestro programa está en el **segmento de código**. Una cosa tenemos clara de nuestro programa principal: siempre debe terminar pasándole el control al sistema operativo (servicio exit). Así, la plantilla queda:

```asm
      .data
test  .asciz "AB"
   
      .text

      #-- Código del programa principal 
      #-- (por hacer)

      #-- Terminar
      li a7, 10  #-- EXIT
      ecall  
```

Para probar la función de swap tenemos que cargar en el primer argumento (a0) la dirección de uno de los caracteres. Por ejemplo del primero. Eso lo hacemos con instrucción la (load address)

```asm
     la a0, test
```

La dirección del otro carácter la introducimos en a1. Como este es un ejemplo sencillo de prueba, la dirección del siguiente carácter es la de test más un byte (pero podría ser otra, esto dependen de la cadena de ejemplo que hayamos usado)

```asm
    addi a1, a0, 1
```

Ahora ya llamamos a la subrutina de swap:

```asm
    jal swap
```

**¡¡CUIDADO!!**. **¡¡PELIGRO!!**. Estamos invocando a una subrutina... el convenio nos obliga a hacer determinadas **acciones**. Una de ellas es que debemos **dar por perdidos** el contenido de **todos los registros temporales** (a0 - a7, t0 - t7). Esto significa que para usarlos tenemos que volver a inicializarlos

Así, para **imprimir la cadena**, hay que **volver a cargar en a0** la dirección de test. Si no se hace, se está violando el convenio

```asm
        la a0, test
	li a7, 4
	ecall
```

Así, nuestro **programa principal** queda de la siguiente forma:

```asm
	.data

#-- Para probar la funcion de SWAP se puede hacer de muchas formas
#-- En el enunciado no se especifica, por lo que se puede hacer como
#-- se quiera
#-- Una forma podría ser colocando dos caracteres, llamar a swap 
#-- y comprobar que se han intercambiado
test:   .asciz "AB"

	.text
	
	
	#-- En a0 ponemos la direccion de "A"
	la a0, test

	#-- En a1 ponemos la direccion de "B": es la de "A" + 1
	addi a1, a0, 1

	#-- Llamamos a swap
	jal swap
	
	#-- Si imprimimos la cadena vemos que se han intercambiado
	#-- los dos caracteres
	#-- tambien se puede comprobar sin imprimir, simplemente
        #-- mirando la memoria al simular paso a paso
	la a0, test
	li a7, 4
	ecall
	
	#-- Terminar
	li a7, 10
	ecall
```

Lo que nos queda es implementar la función de swap. Para ello leemos el primer carácter y lo almacenamos en un registro temporal, por ejemplo el t0. **¡¡CUIDADO!!**. La especificación nos dice que estamos trabajando con caracteres. Es decir, con bytes. Por ello para leer el carácter usamos **lb**

```asm
     #-- Leer el contenido de la direccion indicada en a0 
     la t0, 0(a0)
```

Leemos el segundo carácter, de la misma forma, pero almacenándolo en el registro temporal t1 (por ejemplo)

```asm
    #-- Leer el contenido de a1
    lb t1, 0(a1)
```

Finalmente guardamos los caracteres, pero en las nuevas posiciones:

```asm
    #-- Guardar t1 en la direccion apuntada por a0
    sb t1, 0(a0)
	
    #-- Guardar t0 en la direccion apuntada por a1
    sb t0, 0(a1)
```

Nos podría surgir la duda de si necesitamos **usar la pila** o no. **NO es necesario**. La función de swap **NO** llama a ninguna otra subrutina, por lo que la dirección de retorno se guardará en el registro ra (y no hace falta guardarlo en la pila). También, dado que hemos usado **registros temporales**, no hay que preservar su valor, por lo que no hay que guardarlos en la pila. Conclusión: **No es necesario usar la pila** en la función de swap. ¿Y qué pasa si en tu código estás usando una pila? Daño no hace. Simplemente tu código será menos óptimo porque estás usando unos recursos que en realidad no son necesarios.

La **solución completa** es este programa, almacenado en el fichero swap.asm:

```asm
#-- Funcion de swap

	.data

#-- Para probar la funcion de SWAP se puede hacer de muchas formas
#-- En el enunciado no se especifica, por lo que se puede hacer como
#-- se quiera
#-- Una forma podría ser colocando dos caracteres, llamar a swap 
#-- y comprobar que se han intercambiado
test:   .asciz "AB"

	.text

	#-- En a0 ponemos la direccion de "A"
	la a0, test

	#-- En a1 ponemos la direccion de "B": es la de "A" + 1
	addi a1, a0, 1

	#-- Llamamos a swap
	jal swap
	
	#-- Si imprimimos la cadena vemos que se han intercambiado
	#-- los dos caracteres
	#-- tambien se puede comprobar sin imprimir, simplemente
        #-- mirando la memoria al simular paso a paso
	la a0, test
	li a7, 4
	ecall
	
	#-- Terminar
	li a7, 10
	ecall
	
#-----------------------
#-- Subrutina SWAP
#-- Intercambia los contenidos de las posiciones de memoria pasadas
#-- Entradas:
#--  a0:  Puntero posicion de memoria
#--  a1:  Puntero a otra posicion de memoria
#-- Devuelve: nada
#-----------------------------
swap:
	#-- Leer el contenido de a0
	lb t0, 0(a0)
	
	#-- Leer el contenido de a1
	lb t1, 0(a1)
	
	#-- Guardar t1 en la direccion apuntada por a0
	sb t1, 0(a0)
	
	#-- Guardar t0 en la direccion apuntada por a1
	sb t0, 0(a1)
	
	ret
```

### Apartado 2: reverse.asm

En este apartado nos piden que implementemos la función **reverse**. Como siempre, lo primero que hacemos es **leer las especificaciones**. RECUERDA lo que ocurre si NO cumples las especificaciones. Es algo **muy grave** en ingeniería

La **especficación** de la función reverse es:

* *void reverse*(char *pstr)

Le dedicamos unos minutos a **pensar** sobre ella. Es una función que tiene **sólo 1 argumento de entrada**: la **dirección** de comienzo de la **cadena de caracteres**. NO devuelve ningún argumento. El objetivo de esta función es **dar la vuelta** a la cadena cuya dirección hemos pasado como argumento

Es una función: por tanto la implementamos como una **subrutina**. Como sólo tiene **1 argumento**, se lo tenemos que pasar obligatoriamente por **a0** (el convenio me lo impone). Así, el primer **borrador** de la función sería:

```asm
#------------------------------------------------------------
#-- Subrutina Reverse
#-- Dar la vuelta a la cadena indicada
#-- Entradas:
#--  a0: Puntero al comienzo de la cadena a dar la vuelta
#-- Devuelve: nada
#------------------------------------------------------------  	
reverse:

      #-- Implementar (por hacer)

      #-- Retornar de la subrutina
      ret
```

Seguimos leyendo el enunciado. Nos indican explícitamente que la subrutinan reverse **debe llamar a swap** en algún momento. Esto no es opcional. **Es una especificación**. **Es obligatorio**. Por eso, en algún lugar de la implementación del código, habrá que usar la instrucción **jal swap**


```asm
reverse:

      #-- Implementar (por hacer)

      #-- En algun momento se invoca a swap
      jal swap

      #-- Retornar de la subrutina
      ret
```

¿Y qué implicaciones tiene esto? Bueno, todavía no hemos implementado la función reverse, pero como hay que llamar a una subrutina extern (swap), será necesario **usar la pila**. En cuanto hay más de 2 niveles, será necesario usar la pila para almacenar la dirección de retorno. Si no lo hacemos, nuestro programa NO funcionará

En el **esqueleto** de nuestra subrutina reverse sabemos que habrá que **crear la pila** al empezar, y **recuperarla al terminar**, usando el código estándar:

```asm
reverse:
        addi sp, sp, -32
	sw ra, 28(sp)
	sw s0, 24(sp)
	addi s0,sp,28
	
	#-- Implementar (por hacer)

        #-- En algun momento se invoca a swap
        jal swap

	#-- Recuperar la pila, la direccion de retorno y el frame pointer
	lw ra, 28(sp)
	lw s0, 24(sp)
	addi sp,sp,32

        #-- Retornar
        ret
```

Igual que hicimos en el apartado 1, antes de implementar la función reverse, vamos a implementar el **programa principal**, para asegurarnos que sabemos bien cómo invocar a reverse. En este caso, el **enunciado** nos dice lo que debe hacer el programa principal (no podemos hacer lo que queramos). Debemos llamar a la función reverse pasándole la direcciónn de la cadena "Winter is Coming...", imprimir la cadena al revés y terminar. Nos lo escribirmos en el esqueleto:

```asm
	.data
cad1:   .asciz "Winter is Coming..."

	.text
	
	#-- Llamar a reverse (por hacer)
      
        #-- Imprimir la nueva cadena (por hacer)
	
	#-- Terminar
	li a7, 10
	ecall
```

Para llamar a la función reverse sólo hay que cargar en **a0** la **dirección de la cadena**:

```
  la a0, cad1
  jal reverse
```

**¡¡Cuidado!!**. Ahora tenemos que imprimir la nueva cadena. El convenio nos obliga a volver a inicializar todos los registros temporales que vayamos a usar, por haber llamado a una subrutina. Así que para imprimir la nueva cadena tenemos que colocar la dirección de la cadena de nuevo en a0:

```
   #-- Imprimir la cadena
   la a0, cad1
   li a7, 4  #-- Servicio: PrintString
   ecall
```

Otra posibilidad es guardar la dirección de la cadena en el registro estático **s0**, que no pierde su valor al llamar a la subrutina. El **programa principal** nos queda así:

```asm
#-- Programa reverse

	.data
	
	#-- La especificacion nos indica que la cadena esta definida
	#-- en tiempo de compilacion
cad1:   .asciz "Winter is Coming..."

	.text
	
	#-- Cargar en s0 la direccion de la cadena
	la s0, cad1
	
	#-- Ponemos la direccion en a0 para llamar a reverse
	mv a0, s0
	
	#-- Llamar a reverse
	jal reverse
	
	#-- Imprimir la nueva cadena para comprobar que se ha intercambiado
	mv a0, s0
	li a7, 4
	ecall
	
	#-- Terminar
	li a7, 10
	ecall
```

Ahora ya implementamos la **función reverse**. El dar la vuelta a la cadena es un problema **muy parecido** al del palídromo, que ya hicimos en clase. Hay que tener **dos punteros**, uno al comienzo de la cadena y otro al final. Mediante la llamada a la función **swap** intercambiamos sus valores. Luego hay que incrementar el izquierdo y decrementar el derecho y repetirlo en un **bucle** hasta que el puntero izquierdo sea mayor que el derecho (igual que en el programa del palíndromo). El código final es estae En los **comentarios** encontrarás más explicaciones:

```asm
#-- Programa reverse

	.data
	
	#-- La especificacion nos indica que la cadena esta definida
	#-- en tiempo de compilacion
cad1:   .asciz "Winter is Coming..."

	.text
	
	#-- Cargar en s0 la direccion de la cadena
	la s0, cad1
	
	#-- Ponemos la direccion en a0 para llamar a reverse
	mv a0, s0
	
	#-- Llamar a reverse
	jal reverse
	
	#-- Imprimir la nueva cadena para comprobar que se ha intercambiado
	mv a0, s0
	li a7, 4
	ecall
	
	#-- Terminar
	li a7, 10
	ecall
	
#-----------------------
#-- Subrutinna SWAP
#-- Intercambia los contenidos de las posiciones de memoria pasadas
#-- Entradas:
#--  a0:  Puntero posicion de memoria
#--  a1:  Puntero a otra posicion de memoria
#-- Devuelve: nada
#-----------------------------
swap:
	#-- Leer el contenido de a0
	lb t0, 0(a0)
	
	#-- Leer el contenido de a1
	lb t1, 0(a1)
	
	#-- Guardar t1 en la direccion apuntada por a0
	sb t1, 0(a0)
	
	#-- Guardar t0 en la direccion apuntada por a1
	sb t0, 0(a1)
	
	ret
	
#------------------------------------------------
#-- Reverse  	
reverse:
	addi sp, sp, -32
	sw ra, 28(sp)
	sw s0, 24(sp)
	addi s0,sp,28
	
	#-- a1 apunta también al comienzo de la cadena
	mv a1, a0
avanzar:
	#-- Ir al final de la cadena
	lb t0, 0(a1)
	beq t0, zero, fin_cadena
	
	#-- No hemos llegado al final de la cadena
	addi a1, a1, 1
	b avanzar

	#-- a1 apunta al final
fin_cadena:

	#-- Retrocedemos 1 para que apunte al último carácter
	addi a1, a1, -1
	
	
bucle:	
	#-- Comprobar condicion de salida
	#-- si a0 >= a1 terminar
	bge a0, a1, fin_reverse
	
	#-- Intercambiar a1 y a0
	#-- guardamos a1 y a0 en la pila para NO violar el convenio
	sw a0, -20(s0)
	sw a1, -24(s0)
	
	jal swap
	
	#-- Recuperamos a0 y a1 de la pila
	lw a0, -20(s0)
	lw a1, -24(s0)
	
	
	#-- Incrementar a0
	addi a0, a0, 1
	
	#-- Decrementar a1
	addi a1, a1, -1
	
	 #-- Repetir
	 b bucle 
	
fin_reverse:

	#-- Recuperar la pila, la direccion de retorno y el frame pointer
	lw ra, 28(sp)
	lw s0, 24(sp)
	addi sp,sp,32

	ret
```

### Apartado 3

El apartado 3 es muy fácil de hacer si ya se tiene el anterior. Únicamente hay que usar la cadena que introduce el usuario, en vez de usar una fija. Debemos reservar espacio en el segmento de datos. Como el enunciado NO indica el tamaño, podemos elegir el que queramos, por ejemplo 200 caracteres. La función reverse sería exactamente igual, sólo cambia el programa principal:

```asm
#-- Programa reverse (opcional)

	.data
	
	#-- Reservamos espacio en la memoria
	#-- para la cadena introducida por el usuario
	#-- (Por ejemplo 200 bytes)
cad1:   .space 200

	.text
	
	#-- Cargar en s0 la direccion de la cadena
	la s0, cad1
	
	#-- Pedir cadena al usuario
	mv a0, s0
	li a1, 200
	li a7, 8
	ecall
	
	#-- Llamar a reverse
	jal reverse
	
	#-- Imprimir la nueva cadena para comprobar que se ha intercambiado
	mv a0, s0
	li a7, 4
	ecall
	
	#-- Terminar
	li a7, 10
	ecall
```

Como el enunciado NO nos indica nada sobre cómo llamar a este fichero, podemos elegir el nombre que queramos, por ejemplo **reverse2.asm**. O bien podemos modificar directamente el reverse.asm del apartado anterior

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