## Introdución a C++

tipico holamundo
``` #include <iostream> // library to output data onto the screen
int main() { // function main begins program execution
std::cout << "Hello world in C++!\n"; // show message
return 0; // indicate that program ended successfully
} // end function main 
```

* Intentar usar Gedit: sencillo pero potente.
* Con python o vscode no somos conscientes de de lo que hay debajo.
* 1.Instalar GCC (compilador): sudo apt-get install build-essential
* 2. Para compilar se usa el comando: g++ -o helloworld helloworld.cpp (si se omite el "-o" se le asigna un nombre genérico al archivo "a.out")
* 3. Ejecución: ./<nombre del ejecutable> (se usa ./ para indicar que esta en el directorio concreto donde estas, no como se hace por defecto que se busca en el raiz "/")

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


[![Captura-desde-2023-02-08-11-40-59.png](https://i.postimg.cc/NMhPx88s/Captura-desde-2023-02-08-11-40-59.png)](https://postimg.cc/PL44XwF9)