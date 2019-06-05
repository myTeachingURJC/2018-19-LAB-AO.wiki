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

## Solución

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