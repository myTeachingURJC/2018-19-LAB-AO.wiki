![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L01/Portada/Portada.png)

# Sesión Laboratorio 3: Práctica 1-3

* **Tiempo**: 2h
* **Fecha**: Viernes, 08-Febrero-2019
* **Objetivos de la sesión**:
  * Practicar con el formato de las instrucciones del RISC-V
  * Continuar con las prácticas no guiadas de la sesión anterior
 
## Contenido

* [Guión para el profesor](#gui%C3%B3n-para-el-profesor)
* [Obtener el código máquina de una instrucción en ensamblador](#obtener-el-c%C3%B3digo-m%C3%A1quina-de-una-instrucci%C3%B3n)
* [Obtener la instrucción en ensamblador a partir del código máquina](#obtener-la-instrucci%C3%B3n-en-ensamblador-a-partir-del-c%C3%B3digo-m%C3%A1quina)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Guión para el profesor

* Ejemplo de cómo obtener el código máquina de la instrucción **addi x2, x1, 1**
* Ejemplo de cómo obtener la instrucción correspondiente al código máquina **0x001101B3**

## Obtener el código máquina de una instrucción

Para entender el **formato** de las instrucciones del RISC-V vamos a aprender a **convertir** instrucciones de **lenguaje ensamblador** a **código máquina**. Esta es una operación que realiza el **programa ensamblador**, pero para entender el funcionamiento necesiamos saber hacerlo nosotros

Aprenderemos el procedimiento con un **ejemplo**. Vamos a obtener el código máquina de la instruccción **addi x2, x1, 1**. Necesitamos tener a mano [La chuleta de referencia del RISC-V](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L01/downloads/RISC-V-Reference-Data.pdf)

* **Paso 1**: Identificar el formato de la instrucción. En la **hoja 2** de la [La chuleta de referencia](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L01/downloads/RISC-V-Reference-Data.pdf), buscamos la instrucción **addi** y en la derecha vemos su formato: Es una instrucción de **tipo I**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-01.png)

* **Paso 2**: Obtener el formato de la instrucción. Con el tipo de instrucción encontramos el **formato** en la **página 1** de la chuleta de referencia

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-02.png)

Las instrucciones de este tipo tienen **5 campos**. En esta figura se muestra el formato aislado:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-03.png)

* **Paso 3**: Identificar los campos en la instrucción en ensamblador. Los campos **opcode** y **funct3** están determinado por la instrucción (addi). El **registro destino** se llama **rd**, y el registro fuente es **rs1**. El valor que sumanos es el campo **imm12**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-04.png)

* **Paso 4**: Obtener lo valores binarios de cada campo

  * **Paso 4-1**: Los valores de los campos **opcode** y **funct3** los obtenemos del **paso 1**: del mismo sitio donde hemos encontrado el tipo de instrucción

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-05.png)

Obtenemos que **funct3** es **000**, y el **opcode** es **0010001**. Los dibujamos en su posición dentro del formato de la instrucción:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-06.png)

  * **Paso 4-2**: Los valores de los **registros** son directamente el número del regitro en binario: **rd** = x2 = **00010**. **rs1** = x1 = **00001**. Los dibujamos en su posición en la instrucción

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-07.png)

  * **Paso 4-3**: El valor inmediato lo convertimos a binario directamente y lo ponemos en su campo: **imm2 = 1 = 000000000001**.Ya tenemos la instrucción completa, en binario

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-08.png)

* **Paso 5**: Pasar la instrucción a **hexadecimal**. Agrupamos los bits de 4 en cuatro empezando por la derecha, y los convertimos a sus dígitos hexadecimales correspondientes

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-09.png)

**¡Ya tenemos el código máquina de la instrucción!**. La instrución addi x2,x1,1 traducida a código máquina es **0x0010813**

Podemos **comprobar** muy fácilmente con el **simulador rars** si lo hemos hecho bien. Sólo hay que crear un **documento nuevo** y escribir la instrucción **addi x2,x1,1**:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-10.png)

A continuación la **ensamblamos** y vemos su código máquina en la pestaña **execute**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/ensamblado-11.png)

## Obtener la instrucción en ensamblador a partir del código máquina

Vamos a ver cómo pasar del **código máquina** a la instrucción en **ensamblador**. Este proceso se denomina **desensamblar**. Lo haremos con un ejemplo. **¿Qué hace esta instrucción 0x001101B3?**

* **Paso 1**: Pasar la instrucción a binario. A partir de los dígitos hexadecimales, obtenemos la representación en binario

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/blob/master/wiki/L03/dasm-01.png)

* **Paso 2**: Obtener el campo **opcode**. Todas las instrucciones del RISC-V tienen en común que los **7 bits menos significativos** representan el **campo opcode** (codigo de operación). Lo localizamos: es el **0110011** (0x33 en hexadecimal)

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/dasm-02.png)

* **Paso 3**: Obtener el grupo de instrucciones candidatas. Usando el **opcode**, nos vamos a la segundo hoja de la chuleta del RISC-V (Apartado: Opcodes in numerical order by opcode) y localizamo el grupo de instrucciones que tienen ese opcode. Si sólo hay una, ya la hemos localizado. Pero lo normal es que haya varias. En nuestro caso encontramos **10 instrucciones** que comparten el **opcode 0x33**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/dasm-03.png)

* **Paso 4**: Obtener el **tipo de instrucción**. Mirando la información anterior, vemos que las **10 instrucciones** son de **tipo R**. Por ello, ya sabemos cuál es el formato, y podemos interpretar el resto de campos:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/dasm-05.png)

* **Paso 5**: Obtener el nemónico. Mirando los campos funct3 (0) y funct7 (0) determinamos la instrucción que es, a partir de la misma tabla del paso 2. En este ejemplo se trata de la **instrucción add**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/dasm-06.png)

* **Paso 6**: Obtener el resto de los campos: registros, inmediato, etc... Tenemos que rd = 00011 = 3 = x3. Rs1 = 00010 = 2 = x2. Rs2 = 00001 = 1 = X1. Por tanto la instrucción es **add x3, x2, x1**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/dasm-07.png)

Lo **comprobamos** con el simulador. Escribimos en el editor la instrucción encontrada: **add x3,x2, x1**

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/dasm-08.png)

y ahora **ensamblamos** para obtener el **código máquina** y comprobar que es el mismo que teníamos originalmente:

![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L03/dasm-09.png)

## Actividades NO guiadas

* Continuar trabajando con el guión de la práctica 1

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