![](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/Ejercicios/portada/Portada.png)

# Solución al examen de prácticas de Abril-2019

El examen de prácticas fue el 26-Abril-2019. Aquí está disponible el enunciado y las soluciones

* **IMPORTANTE**: El enunciado de un examen se consideran las **especificaciones** de un mini-proyecto a realizar. En ingeniería partimos siempre de unas especificaciones, y a partir de ellas tenemos que solucionar un problema. Si se implementa otra cosa diferente a lo indicado en estas especificaciones, **tu solución NO es válida**. Por eso siempre es muy importante dedicar tiempo a entender bien el enunciado, y asegurarse de que cumplimos con las restricciones impuestas en él

## Enunciado
 
* [Examen-abril-2019.pdf](https://github.com/myTeachingURJC/2018-19-LAB-AO/raw/master/wiki/Ejercicios-II/enunciados/Enunciado-abril-2019-v3.pdf)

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

## Solución (con explicaciones)

Lo primero que hacemos siempre, antes de escribir código, es **pensar**. Hay que leer bien el enunciado, y asegurarnos de que entendemos perfectamente lo que me están pidiendo. Hay que decicarle tiempo a esta tarea

### Apartado 1: swap.asm

Me piden que implemente la función **void swap(char *pa, char *pb)**. Me la están dando en notación de **lenguaje C**, para que no haya ambigüedad. Somos ingenieros, por lo que las cosas tienen que estar muy bien especificadas

Dedicamos tiempo a estudiar la **especificación** de esta función, para entenderla bien, antes de implementarla. Tiene **2 argumentos de entrada**, que se han llamado pa y pb. Son **punteros a carácter**. Esto significa que lo que se pasan son dos **direcciones de memoria**. Son las direcciones de memoria de los caracteres que queremos intercambiar. La función de swap NO devuelve ningún argumento de salida

¿Cómo implementamos funciones en el RISC-V? Las funciones las implementamos como **subrutinas**. Tenemos que hacer la **subrutina swap**, que intercambia el contenido de dos posiciones de memoria que se pasan como argumentos. **El convenio** nos impone cómo se debe realizar el **paso de parámetros**: el **primer** argumento siempre por **a0** y el **segundo** por **a1**. ¡Y ya está!. Si usamos otros registros estamos violando el convenio

Con esta información ya podemos escribir el borrador de la subrutina de swap. Usamos **comentarios** para describir todo lo que sabemos sobre swap, y así no violar ni el convenio ni incumplir especificaciones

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







(TODO)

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