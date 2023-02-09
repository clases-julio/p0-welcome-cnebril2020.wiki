## Introdución a C++

Empezamos la travesía de esta asignatura con lo que va a ser nuestro compañero hasta el fin del cuatrimestre: **C++**. Empezamos analizando el típico *holamundo* tanto por ser uno de los programas mas básicos como por su relevancia historia.

``` 
#include <iostream>                    // libreria necesaria para ejecutar el programa (esencial en todos los programas)
int main() {                           // el programa empieza la ejecución
std::cout << "Hello world in C++!\n";  // se muestra por la salida estándar (terminal) la cadena de caracteres
return 0;                              // indica que la función 'main' finalizó correctamente (se puede usar también 'EXIT_SUCCESS')
}                                      // la función main se cierra
```
### Intrucciones para compilar y ejecutar.

1. Instalar GCC (compilador): sudo apt-get install build-essential
2. Para compilar se usa el comando: ``` g++ -o helloworld helloworld.cpp ``` (si se omite el "-o" se le asigna un nombre genérico al archivo "a.out")
3. Ejecución: ```./<nombre del ejecutable> ``` (se usa ./ para indicar que esta en el directorio concreto donde estas, no como se hace por defecto que se busca en el raiz "/")

### Editar codigo.

Se recomienda usar **Gedit** (editor de textos de Linux) para editar código, herramienta sencilla pero potente. Usando Pycharm o Visual Studio Code no somos realmente de lo que hay debajo. Se recomiendan configurar un par de detalles para no tener ningun problema en el futuro:

1. Insertar espacios en vez de tabuladores. Esto ayuda a que tu código tenga mas portabilidad, es decir, que no dependa de que máquina se ejecute, en caso contrario podría haber problemas de compatibilidad.

[![Captura-desde-2023-02-08-11-34-33.png](https://i.postimg.cc/Vsb7W9wr/Captura-desde-2023-02-08-11-34-33.png)](https://postimg.cc/Hjd4pyVd)

2. Diferenciar entre espacios y tabuladores. Esta opcion te ermite que sea mas visual diferenciar entre estos dos espaciadores que a menudo se confunden.


<p align="center">
  <img width="1000" height="1000" src="https://i.postimg.cc/NMhPx88s/Captura-desde-2023-02-08-11-40-59.png">
</p>
[![Captura-desde-2023-02-08-11-40-59.png](https://i.postimg.cc/NMhPx88s/Captura-desde-2023-02-08-11-40-59.png)](https://postimg.cc/PL44XwF9)

* Configurar Gedit: capturas enviadas al correo, dibujar espacios (diferenciar espacios de tabuladores para que tu codigo sea "universal" y no haya problema en cualquier ordenador)
* LaTex: lenguaje muy útil y profesional.
* dico duro (HDD/SSD), RAM (memoria), procesador y registros (los mas cercanos al procesador)
* 1. disco duro: se guarda aqui el .cpp (memoria segura --> perdura en el tiempo)
* 2. RAM: memoria rápida pero volátil (si se reinicia el ord. se borra) --> se aloja aqui el ejecutable
* 3. el procesador lo va ejecutando y tiene el PC (puntero de cola) guiandole desde el archivo alojado en la RAM.

* using namespace std: puedes omitir poner "std::cout" todo el tiempo (cin: teclado --> entrada estandar [aunque se puede modificar], cout: pantalla --> salida estándar)
* prg hello world: return 0 (EXIT_SUCCESS) --> salida del programa exitosa
* comentar en el programa
* explicar los ejemplos de ejecución de los programas de la ppt
* camelcase: getTotal --> notación mas útil (al hacer doble click en get_total te la separa en 2)
* grupo de desarrollo --> se usan librerias (".h") #include "library.h"
* fichero de configuración para añadir la herramiento make --> desarrollar en casa


