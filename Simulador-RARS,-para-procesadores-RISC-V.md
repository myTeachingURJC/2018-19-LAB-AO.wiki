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

* **Dar permisos de ejecución** al fichero rars.jar y hacer doble click:

(animación)

* **Configución**: 

Es necesario editar el fichero **/etc/java-11-openjdk/accessibility.properties**. Lo podemos hacer ejecutando desde el terminal con este comando:

```
sudo gedit /etc/java-11-openjdk/accessibility.properties
```

Y añadimos el **carácter #** delante de la siguiente línea para comentarlo

```
assistive_technologies=org.GNOME.Accessibility.AtkWrapper
```
Grabamos el ficheros pinchando en **SAVE**

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-03.gif)

* **Descargar el fichero** [Mars4_5.jar](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/Downloads/Mars4_5.jar), que tiene la versión 4.5 de MARS, que será el que usemos en el laboratorio

* **Abrir un terminal y arrancarlo**

Abrimos un **terminal dentro** de la carpeta donde tenemos el simulador descargado y ejecutamos el **siguiente comando** para lanzarlo:

```
java -jar Mars4.5.jar
```

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-5.gif)

A los pocos segundos nos aparecerá una **pantalla** como esta:

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-04.png)

¡Ya tenemos el entorno listo para aprender MIPS! :-)

# Probando un programa hola mundo

Desde los ordenadores del [laboratorio de Linux de la ETSIT-URJC](https://labs.gsyc.urjc.es/), lo primero que debes hacer es **descargar el fichero** [Mars4_5.jar](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/Downloads/Mars4_5.jar), **abrir un terminal** en el lugar donde lo tengas guardado y **ejecutar** el comando:

```
java -jar Mars4.5.jar
```

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-6.gif)

También lo puedes abrir **SIN** necesidad de usar **el terminal**. Sitúate sobre el fichero **Mars4.5.jar** y con el **botón derecho** accede a sus propiedades. En la pestaña de **permisos** activa la casilla que pone "Permitir la ejecución del programa" (Allow executing file as program). Cierra la ventana y haz **doble click** sobre el fichero 

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-12.gif)

Todavía **NO lo sabemos manejar**, ni sabemos nada del **procesador MIPS**, pero vamos a **ejecutar nuestro primer programa** para comprobar que todo está funcionando, y familiarizarnos un poco con el entorno

* **Paso 1:** Descargar el fichero en ensamblador con el programa hola mundo: [hola_mundo.asm](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/Downloads/hola_mundo.asm) (Pulsar el botón derecho y la opción "Save Link as...")

El **programa** es este:

```
# Mi programa hola mundo
# Esto son comentarios
.data
str:
.asciiz "Hola Mundo en MIPS32\n"
.text
main: la $a0, str
li $v0, 4
syscall
li $v0, 10
syscall
```

* **Paso 2**: Abrir el fichero desde el entorno

Usando la opción **File/Open** abrimos el fichero **hola_mundo.asm**

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-7.gif)

* **Paso 3**: Ensamblamos el programa

Esta acción **analiza** el programa en **ensamblador** y genera el **código máquina**. Esto ya lo veremos, pero el código máquina es el verdadero programa que entiende el procesador, y que se **almacena en memoria**

Para ensamblar pinchamos en la herramienta **Assemble**. Si todo ha ido bien, y el programa no tiene errores de sintáxis, se nos cambia automáticamente a la **pestaña Execute** donde podemos ver el contenido de la **memoria** (aunque ahora no entendemos nada todavía)

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-8.gif)

Podemos volver a la pestaña donde estaba nuestro **programa original** pinchando en **Edit**. En la consola en la parte inferior nos aparece un **mensaje** indicando que el **ensamblado** se ha realizado **correctamente**:

```
Assemble: operation completed successfully.
```

* **Paso 4**: Ejecutar el programa

Para ejecutar el programa pinchamos en el botón de **Run** en la parte superior. En la parte inferior nos aparecen **dos mensajes**, uno que lo ha generado **nuestro programa**, y otro del simulador indicando que el **programa se ha terminado de ejecutar**

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-9.gif)

Sí, efectivamente, este programa Hola mundo **saca por pantalla** la cadena: 

```
Hola Mundo en MIPS32
```
**¡Hemos ejecutado nuestro primer programa en el procesador MIPS!**

* **Paso 5**: Volver a ejecutar el programa

Normalmente, para probar nuestros programas tendremos que **ejecutarlos varias veces**. Para volver a ejecutarlo **borramos la consola** inferior (opcional) pulsando el **botón Clear**. A continuación pinchamos en el **botón RESET MIPS**, en la parte superior, y volvemos a **ejecutar el programa** como en el paso anterior

![](https://github.com/Obijuan/URJC-Gsyc-2018-2019-Arquitectura-Computadores/raw/master/wiki/I1/mars-10.gif)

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

* [Simulador MARS](http://courses.missouristate.edu/KenVollmar/mars/)
* [Procesador MIPS (Wikipedia)](https://es.wikipedia.org/wiki/MIPS_(procesador))
* [Universidad Rey Juan Carlos de Madrid](https://www.urjc.es/)
* [Escuela Técnica Superior de Ingeniería de Telecomunicaciones (URJC)](https://www.urjc.es/universidad/facultades/escuela-tecnica-superior-de-ingenieria-de-las-telecomunicaciones/content/etsit-escuela-tecnica-superior-de-ingenieria-de-telecomunicacion)
* [Laboratorios de Linux de la URJC](https://labs.gsyc.urjc.es/)




