![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/L04/portada/Portada.png)

# Sesión Laboratorio 4: Práctica 2-1

* **Tiempo**: 2h
* **Fecha**: Viernes, 15-Febrero-2019
* **Objetivos de la sesión**:
  * (TODO)

## Contenido

* [Introduciendo valores en los registros](#introduciendo-valores-en-los-registros)
* (TODO)
* [Actividades NO guiadas](#actividades-no-guiadas)
* [Autores](#autores)
* [Licencia](#licencia)
* [Enlaces](#enlaces)

## Introduciendo valores en los registros

Para **cargar valores** en los **registros** del RISC-V usamos la **instrucción básica addi**, haciendo que el registro fuente (rs1) sea el **registro 0** (x0). Así, por ejemplo, si queremos almacenar el número 25 en el registro x5, hacemos lo siguiente:

```asm
addi x5,x0,25  # Almacenar 25 en x5
```
Esta operación calcula lo siguiente: **x5 = x0 + 25**. Pero como **x0** siempre vale **cero**, es equivalente a la operación **x5 = 25**

* **Actividad 1**: Comprobarlo en el simulador. Introducir la instrucción anterior y comprobar que el registro x5 toma el valor 25 (0x19 en hexadecimal). Desde el menú **Settings/Values Displays in Hexadecimal** del RARS podemos cambiar la visualización de los registros entre **decimal** y **hexadecimal**

## Llamadas al sistema

(mapa de memoria)

## Actividades guiadas

(TODO)

Estas **actividades** se realizan en vivo. Sigue las **indicaciones del profesor**

## Actividades NO guiadas

* **Guión práctica 2**:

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