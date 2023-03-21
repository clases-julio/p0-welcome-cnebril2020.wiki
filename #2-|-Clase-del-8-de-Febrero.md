# Introducción a C++

## Analizando '_Helloworld_'

Empezamos la travesía de esta asignatura con lo que va a ser nuestro compañero hasta el fin del cuatrimestre: **C++**. Empezamos analizando el típico *holamundo* tanto por ser uno de los programas mas básicos como por su relevancia historia.

``` 
#include <iostream>                      // librería necesaria para ejecutar el programa (esencial en todos los programas)
int main() {                             // el programa empieza la ejecución
  std::cout << "Hello world in C++!\n";  // se muestra por la salida estándar (terminal) la cadena de caracteres
  return 0;                              // indica que la función 'main' finalizó correctamente (se puede usar también 'EXIT_SUCCESS')
}                                        // la función main se cierra
```
## Intrucciones para compilar y ejecutar.

1. Instalar GCC (compilador): sudo apt-get install build-essential
2. Para compilar se usa el comando: ``` g++ -o helloworld helloworld.cpp ``` (si se omite el "-o" se le asigna un nombre genérico al archivo "a.out")
3. Ejecución: ```./<nombre del ejecutable> ``` (se usa ./ para indicar que esta en el directorio concreto donde estas, no como se hace por defecto que se busca en el raíz "/")

## Editar código.

Se recomienda usar **Gedit** (editor de textos de Linux) para editar código, herramienta sencilla pero potente. Usando Pycharm o Visual Studio Code no somos realmente de lo que hay debajo. Se recomiendan configurar un par de detalles para no tener ningun problema en el futuro:

1. Insertar espacios en vez de tabuladores. Esto ayuda a que tu código tenga mas portabilidad, es decir, que no dependa de que máquina se ejecute, en caso contrario podría haber problemas de compatibilidad.

<p align="center">
  <img src="https://i.postimg.cc/Vsb7W9wr/Captura-desde-2023-02-08-11-34-33.png">
</p>

2. Diferenciar entre espacios y tabuladores. Esta opción te permite que sea mas visual diferenciar entre estos dos espaciadores que a menudo se confunden.

<p align="center">
  <img src="https://i.postimg.cc/NMhPx88s/Captura-desde-2023-02-08-11-40-59.png">
</p>

En caso de no tener disponible este plugin, insertar en cualquier terminal estos comandos:
1. ```sudo apt-get update -y```
2. ```sudo apt-get install -y gedit-plugin-draw-spaces```

## Makefile
*explicar el fichero makefile con el ejemplo de la ppt y aprovechar para explicar, por encima, librerías.
*explicar con mas enfásis los ejemplos de ejecucion de los programas de la ppt
*grupo de desarrollo --> se usan librerias (".h") #include "library.h"
*fichero de configuración para añadir la herramiento make --> desarrollar en casa


## ¿Como se ejecuta internamente un programa?

En el proceso de ejecución de un programa contamos con estos elementos del ordenador:
1. dico duro (HDD/SSD)
2. RAM (memoria)
3. procesador y registros (los mas cercanos al procesador)

A continuación, y de forma resumida, esto es lo que sucede:
1. En el disco duro se guarda el .cpp (memoria no volátil, es decir, perdura en el tiempo)
2. RAM: memoria rápida pero volátil donde se aloja el ejecutable (en caso de reiniciar el ordenador, la información se borra)
3. El procesador lo ejecuta y tiene el PC (puntero de cola) guiándole desde el archivo alojado en la RAM.

## Comentarios y/o recomendaciones

* 'cin' --> entrada estándar, normalmente es el teclado (aunque se puede modificar).
* 'cout' --> salida estándar, la terminal.
* Si usas ```using namespace std``` puedes omitir escribir "std::cout" todo el tiempo.
* Comentar el programa es un hábito muy útil de cara a futuras experiencias laborales, donde se trabajan en espacios colaborativos.
* Se recomienda usar 'camelCase', un estilo de escritura que consiste en separar palabras con mayúsculas empezando siempre la palabra con minúscula. Ej: getTotal (para el nombre de una función)



