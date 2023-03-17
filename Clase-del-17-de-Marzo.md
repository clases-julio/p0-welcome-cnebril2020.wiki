* Puede haber varios constructores, pero solo 1 destructor.

* El modificador inline. Si dentro de un fichero de cabeceras (.h) especificas una función, el compilador decide si lo sustituye en el programa principal (normalmente lo hace si es pequeña la función). Si ocurre esto esta definiendo una función _inline_.  

(La CPU la gestiona el sistema operativo, si tengo _n_ procesos en el sistema, el SO reparte la CPU entre todos los procesos (mediante algoritmos específicos). Cuando está ejecutando un proceso 1, si salta a procesar el 2º de ellos y el 1º no ha acabado, se tiene que guardar su estado para cuando vuelva. Cuando pasa a procesar el 2º se produce un cambio de contexto, esto requiere un tiempo. Un proceso sale de la ejecución de la CPU, ya sea porque se te acaba el tiempo o bien porque el proceso hace una llamada al SO.) --> SE PRETENDE EXPLICAR EL CAMBIO DE CONTEXTO

* Con las funciones _inline_ realmente NO se produce un cambio de contexto como tal (como el explicado de cambio entre procesos). Se suele usar cuando se tiene muy claro porque usarlo y que voy a ganar con ello (no recomendable por lo general). Cuando se sustituye, se produce un agrandamiento del código, ya que estoy sustituyendo el código desarrollado de la función, cada vez que se la invoca. 

* "using namespace std;", problema al llamar a funciones que se llaman igual, de dos librerías diferentes. Si no hay colisión de nombres de funciones de paquetes distintos, se puede usar, como todo: hay que valorar.

* "const" --> atributos que no queremos que cambie su valor. Si intentamos modificar una "const" el compilador nos avisa. Normalmente cuando declaramos una función que consulta una "const" (es decir que su valor no cambia), definimos la propia función como "const" también. Declarar "const" todos los métodos que no modifiquen el objeto. Ejemplo --> trabajamos con la clase Empleado() tiene 2 atributos de tipo "const" como serían la fecha de nacimiento y del contrato. 

* static --> un atributo que se comparte entre todas las instancias de la clase. No tiene cada uno una copia del atributo, todas las instancias comparten el mismo atributo (si no fuese "static" cada uno tendría su propia copia de atributos). También pueden haber miembros/métodos estáticos

* explicit --> hay que invocar de forma explícita al constructor (si no hay constructor se invoca uno por defecto). Si se usa "explicit" se fuerza a usar ese constructor, si no se pone ningún argumento, que se arme la clase con los atributos definidos en el constructor "explicit".

* 2 tipos de constructores: constructor por valores (le pasas unos valores, y defines los atributos con ellos) o por copia (le pasas un objeto por argumento, y copias sus valores)

* Cada vez que hago new() tiene que haber un delete(). Normalmente se ubican en el constructor y destructor respectivamente. El código ha de ser simétrico.

* Declarar una función amiga o "friend" de otra clase implica que tenemos acceso a los miembros tanto públicos y privados de una determinada clase. Para comparar objetos de la misma clase, se implementan operadores propios, por ejemplo el comparador "==", donde se crea una función que compara los atributos de los clases iguales. A veces estas funciones/operadores tienen que acceder a atributos privados (desde fuera nadie puede consultar el valor de los atributos), si me declaro una función "friend" de una clase, puede acceder a los atributos privados de la clase para poder comparar, por ejemplo. ¿Cuando tiene sentido esto? Se suele usar en la sobrecarga de operadores, por ejemplo usar el "==" para comparar clases del mismo tipo (normalmente se usan con variables iguales). Para poder hacer esto, necesitas acceder a los atributos privados, por lo tanto este operador "==" tiene que ser "friend" de la clase Date, por ejemplo. La relación "friend" no es simétrica ni transitiva.

* Hay que diferenciar lo que me declaro el tiempo de compilación y en tiempo de ejecución. Si declaro variables, las reserva en static/data, es decir, en tiempo de compilación estoy reservando memoria. Si declaro una variable con new(), reservo memoria para ellos en tiempo de ejecución, se guarda en el Heap, y te devuelve una dirección de memoria. En el caso de Java, cada vez que se pierde la referencia a la dirección de memoria, lo elimina del Heap. En el caso de C++ esto no es así y el código tiene que ser simétrico, es decir, por cada new() hay un delete(). Si quieres reservar memoria dinámica con "new()", necesitas saber el tamaño específico de la memoria a reservar, y el compilador te la asigna contiguamente. 

* Para asignar memoria en la practica para los usuarios, por ejemplo, que son un numero indefinido, de forma dinámica no queda otra que hacerlo con una lista enlazada.




















* 
