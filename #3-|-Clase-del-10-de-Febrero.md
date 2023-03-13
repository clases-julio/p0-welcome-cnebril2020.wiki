# C++

Existe una particularidad en C++ que tiene que ver con el desbordamiento de datos almacenados en variables, se le suele llamar _overflow_. Un ejemplo práctico sería este programa ```test.cpp```:
```C++ filename = "test.cpp"
#include <iostream>


int main(){
  char hola[1];
  char adios[1];

  std::cout << "Write a character: ";
  std::cin >> hola;

  std::cout << "Character:" << hola << std::endl;
  std::cout << "Character2:" << adios << std::endl;
}
```
Si introducimos "12345678901234567890", al ejecutar el programa, su salida sería:
<p align="center">
<img src="https://i.postimg.cc/x8xy1GMn/Screenshot-from-2023-02-18-20-41-51.png">
</p>
