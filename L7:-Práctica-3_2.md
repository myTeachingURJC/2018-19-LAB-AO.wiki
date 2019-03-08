![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L06/portada/Portada.png)

# Sesión Laboratorio 7: Práctica 3-2

* **Tiempo**: 2h
* **Fecha**: Viernes, 8-Marzo-2019
* **Objetivos de la sesión**:
  * Seguir practicando con bucles y saltos condicionales
  * Conversión entre caractéres alfanuméricos y números
  * Detectar palíndromos

## Contenido

* [Guión para el profesor](#gui%C3%B3n-para-el-profesor)
* [Caracteres alfanuméricos: tabla ASCII](#caracteres-alfanum%C3%A9ricos-tabla-ascii)
  * [Ejemplo 1: Codificación en ascii](#ejemplo-1-codificaci%C3%B3n-en-ascii)
  * [Conversión carácter - código ASCII en python](#conversi%C3%B3n-car%C3%A1cter---c%C3%B3digo-ascii-en-python)
  * [Códigos ascii de los dígitos decimales](#c%C3%B3digos-ascii-de-los-d%C3%ADgitos-decimales)
  * [Conversión entre un carácter decimal ascii y su número](#conversi%C3%B3n-entre-un-car%C3%A1cter-decimal-ascii-y-su-n%C3%BAmero)
* [Jugando con palíndromos](#jugando-con-pal%C3%ADndromos)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Guión para el profesor

* Caracteres alfanuméricos: Tabla ASCII
* Conversión de un dígito ASCII decimal a número
* Ejemplo de detección de un palíndromo

## Caracteres alfanuméricos: Tabla ASCII

Los procesadores son **sistemas digitales**. Esto significa que funcionan con **números**. Son capaces de **almacenar**, **transportar** y **transformar números**. Estos números representan **instrucciones** o **datos**. Los números usados como datos pueden a su vez representar una **imagen**, un **vídeo**, un **sonido**, un **carácter**...

Los caracteres son **letras** (a,b,c...), **dígitos** (0,1,2...) o **signos de puntuación** (espacios, comas, paréntesis...). Para representar caracteres se usa una **codificación**: se asignan números para representar cada caracter. Una codificación muy extendida es el [Código ASCII](https://es.wikipedia.org/wiki/ASCII). Es el que usaremos

Así, por ejemplo, el código ASCII correspondiente a la **letra 'G'** es el **71** (0x47), y para la **letra 'g'** el **103** (0x67)

Cuando escribimos un caracter con sus **comillas**: 'g', en realidad nos estamos refiriendo a su **código ASCII**. En este caso sería el número 71

### Ejemplo 1: Codificación en ASCII

Desde nuestros programas en ensamblador podemos **referirnos** al código ASCII de cualquier carácter colocando las **comillas simples**. En este ejemplo cargamos en los registros **t0** y **t1** los valores ASCII correspondientes a los caracteres **'g'** y **'G'**

```asm
#-- Ejemplo de codificacion en ascii
#-- Usando las comillas simples nos
#-- referimos al código ASCII de un carácter

	.text
	
	#-- Que valores se cargan en t0 y t1?
	li t0, 'G'  
	li t1, 'g'
	
	#-- Terminar
	li a7, 10
	ecall
```

* **Ejecutar** el programa anterior, y observar los **valores** que se cargan en t0 y t1. **Comprobar** en una tabla ASCII que efectivamente se corresponden con los caracteres G y g

### Conversión carácter - código ASCII en python

El **intérprete de python** se pueden usar para obtener los códigos ASCII de un carácter, o lo contrarios: el carácter que se corresponde con un código ASCII. Simplemente abrimos el intérprete de python desde un terminal y ejecutamos las siguientes órdenes:

* **ord('g')** : Obtener el código ASCII del carácter g
* **chr(103)** : Obtener el carácter cuyo código ascii es 103

```python
$ python3
Python 3.6.7 (default, Oct 22 2018, 11:32:17) 
[GCC 8.2.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> ord('g')
103
>>> chr(103)
'g'
>>> 
```

En esta **animación** se muestra en funcionamiento:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L07/ascii-01.gif)

### Códigos ASCII de los dígitos decimales

Los **dígitos decimales** 0, 1, 2 ... 9 también son **caracteres**. Y por tanto tienen un código ASCII asociado. Así, el número 2, es **diferente** del carácter '2'. El primero es un número (0x02) y el segundo es el código ascii asociado al carácter 2: 0x32

Los códigos ASCII asociados los caracteres '0' al '9' se muestran en esta tabla:

| Carácter | Código ASCII | Código ASCII (hex) |
|----------|--------------|--------------------|
|    0     |  48          |  0x30              |
|    1     |  49          |  0x31              |
|    2     |  50          |  0x32              |
|    3     |  51          |  0x33              |
|    4     |  52          |  0x34              |
|    5     |  53          |  0x35              |
|    6     |  54          |  0x36              |
|    7     |  55          |  0x37              |
|    8     |  56          |  0x38              |
|    9     |  57          |  0x39              |

### Conversión entre un carácter decimal ASCII y su número

Para convertir un **carácter ASCII numérico** en el número que representa sólo hay que restar el valor **0x30**, que se corresponde con el carácter ASCII '0'. Así, si queremos convertir el **carácter '1'** en el **número 1**, hay que hacer esta operación:  **'1' - '0'**, que representa la resta de sus códigos ascii: **49 - 48 = 1**

En este programa en ensamblador se muestra un **ejemplo** de conversión del carácter '2' al número 2. El carácter '2' se introduce en el registro **t1** y en el regitros **t2** se deja el resultado de la conversión:

```asm
#-- Ejemplo de conversión de un digito decimal ASCII
#-- a su número

	.text
	
	#-- En t1 ponemos el carácter '2'
	#-- Es el que queremos convertir a numero
	li t1, '2'
	
	#-- En t0 metemos el caracter '0' que usaremos
	#-- para hacer la conversion
	li t0, '0'
	
	#-- Realizar la conversion
	#-- t2 = t1 - t0  ('2' - '0') 
	sub t2, t1, t0
	
	#-- Terminar
	li a7, 10
	ecall
```

* **Ejecutar** el programa y comprobar el resultado. En t1 tenemos 0x30, y en t2 el 2

## Jugando con palíndromos

Un [palíndromo](https://es.wikipedia.org/wiki/Pal%C3%ADndromo) es una palabra que se lee igual al derecho que al revés. Por ejemplo, **rotor** es un palíndromo

Para **practicar** los bucles y el manejo de cadenas de caracteres, vamos a hacer un programa que **pida al usuario** una cadena y que detecte si es un **palíndromo** o no

Antes de empezar a programar, hay que pensar **cómo resolver el problema** (el algoritmo) y luego se implementa. El **algoritmo** que usaremos se explica a continuación

* Una vez que el usuario **ha introducido la cadena**, quedará **almacenada en memoria** y tendremo un **registro** que contendrá la dirección donde se encuentra el **primer carácter** de esta cadena. Este registro es lo que llamamo un **puntero**

**NOTA**: Al usar el servicio 8 (ReadString), se almacena la cadena con los caracteres '\n' y '\0' al final

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L07/palindromo-01.png)

* Utilizaremos **dos punteros**, uno que apunte al **carácter izquierdo** y otro al **derecho**. Para obtener el puntero derecho, copiamos el puntero inicial y lo incrementamos hasta llegar al '\0' (detectar el final de la cadena) y luego retrocedemos 2 caracteres, para apuntar al carácter de la derecha

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L07/palindromo-02.png)

* **Leemos** los **caracteres** apuntados por ambos punteros. Si son **diferentes**, la palabra **NO es un palíndromo**, por lo que terminamos. Pero si son **iguales**, hay que **actualizar los punteros** para apuntar a los siguientes caracteres. El puntero izquierdo lo **incrementamos**, y el derecho lo **decrementamos**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L07/palindromo-03.png)

* **Repetimos** la operación anterior. Cuando llegamos a la situación en la que los punteros "se cruzan" (el derecho es menor que el izquierdo) entonces sabemos que la palabra **SÍ es un palíndromo**, y terminamos

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L07/palindromo-04.png)

Este es el **código**

```asm
#-- Determinar si una cadena es un palindromo o no
#-- El usuario debe introducir la palabra por la consola
#-- Ejemplos de palindromos:  rotor

	.data
	
	#-- Almacenamiento de la cadena introducida por el usuario
cadena:	.space 1024

	#-- Mensajes a imprimir en la consola
pal_si:  .asciz "ES UN PALINDROMO"
pal_no:  .asciz "NO es palindromo"

	.text
	
	#-- Esperar a que el usuario introduzca la cadena
	la a0, cadena
	li a1, 1024
	li a7, 8 #-- ReadString
	ecall 
	
	#-- Inicializar los punteros a la cadena
	#-- t0: Puntero izquierdo
	#-- t1: Puntero derecho
	la t0, cadena
	mv t1, t0
	 
	#----------- Actualizar t1 para que apunte al final de la cadena
	#-- Comprobar si el caracter actual es 0
bucle1:
	lb t2, 0(t1)
	beq t2, zero, final_cadena
	
	#-- Apuntar al siguiente caracter
	addi t1, t1, 1
	b bucle1
	
final_cadena:	
	#-- t1 apunta al final de la cadena
	#-- Hay que retroceder 2 caracteres: uno es el 0, el otro \n
	addi t1, t1, -2
	
	#-- Ahora t1 apunta al último carácter ASCII legible
	#-- Que comiencen los juegos del palindromo!

bucle:		
	#-- Condicion de salida: si el puntero derecho (t1) 
        #   es menor que el izquierdo (t0):Terminamos: 
        #   es un palindromo
	blt t1, t0, es_palindromo
	
	#-- Leer caracteres izquierdo (t2) y derecho (t3)
	lb t2, 0(t0)
	lb t3, 0(t1)
	
	#-- Si no son iguales: no es un palindromo
	bne t2, t3, no_palindromo
	
	#-- Actualizar los punteros
	addi t0, t0, 1  #-- Puntero izquierdo
	addi t1, t1, -1 #-- Puntero derecho
	
	#-- repetir
	b bucle
	

	#------- La palabra NO es un palindromo
no_palindromo:	
	#-- Imprimir mensaje
	la a0, pal_no
	li a7, 4  # -- PrintString
	ecall
	
	b fin

						
	#--------- La palabra SÍ es un palíndromo
es_palindromo:
	
	#-- Imprimir mensaje
	la a0, pal_si
	li a7, 4  #-- PrintString
	ecall

fin:	
	# -- Terminar
	li a7, 10
	ecall #-- Exit
```

## Actividades NO guiadas

* Continuar con la práctica 3
* **Guión práctica 3**: [practica3.pdf](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L06/guion/practica3.pdf)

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