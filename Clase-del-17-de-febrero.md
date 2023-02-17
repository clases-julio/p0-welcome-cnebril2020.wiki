# Introducción a POO

c++ --> se basa en c pero se le añade la programación orientada a objetos.

java y c++ usan clases no clonación de objetos como python. 

programación estructurada: forma habitual de programar. Se sigue el fuljo de ejecución de forma secuencial, empezando con la primera instrucción y siguiendo el puntero de cola. 

POO --> forma de abordar el problema diferente, se asemeja mas a la vida real.

puede haber diversos motivos para elegir el programa que vamos a usar, como puede ser la optimización y el bajo uso de memoria --> en este caso se usara c o c++.

Lenguaje de alto nivel de abstracción del lenguaje de la máquina.

Objetos: tener claras las caracteristicas generales y los especificos de cada objeto. Por ejemplo Person() contiene diferentes atributos: nombre, edad... y Profesor() es una Person() con caracteristicas especificas como puede ser departamento, especificación...

Atributos de objetos: normalmente sulen ser privados --> desde fuera no se puede ni ver ni modificar. Por otra parte, existen metodos que te permiten ver o modificar los atributos, por ejemplo, en la clase Animal() con atributos -"color" y -"patas" (el "-" significa privado) y dos métodos como +getColor() o +setColor(). Como consecuencia pueden haber clases hijas como Perro() o Gato() que hereden los atributos de Animal(). Se usa camelCase, las clases van en mayúscula.

Las clases son como un tipo de datos.

Los atributos pueden ser de cualquier tipo, incluso clases, ej: Dueño() tiene un atributo tipo Perro().

objeto = atributos + metodos

Interfaz: metodos públicos de una clase concreta. Tienen que estar bien definidas para poder comunicarse entre objetos. De Animal() a Perro() y Gato() hay muchos niveles mas. 
 
La clase es una estructura (como un struct en C). Defines una clase Perro() y luego tienes a Goofy como objeto que es de tipo Perro() y metodos. Al declarar "int num" es como si hiecese "Perro goofy". 

Mirar lo de declarar variables en tiempo de ejecución y tiempo de compilación (mirar foto). En C y C++ no hay recolector de memoria, es decir, las varibles que surgen en ejecución y se guardan en el montón/heap en el momento que nada apunta a ellas las tengo que eliminar yo manualmente, no como en java que hay un recolector de basura que, automaticamente, lo hace el solo. Las variables de compilación son las que yo defino en mi programa se guardan en static/data. 

Sobrecarga de metodos tambien funciona con el constructor del objeto (__init__ de python). Numero y tipos de argumentos --> en eso se diferencian los métodos sobrecargados.

Hacer un buen Análisis/Diseño del problema ahorra mucho tiempo en la implementación. Encapsulación --> recurrir a una clase global que relacione todos los objetos propios de esta. Herencia --> nos permite reutilzar codigo y jerarquizarlo todo. Polimorfismo se resuelve en tiempo de ejecución. Array de animales pero luego cada animal hace su sonido dependiendo de su +makeSound().

Para obtener una visión global del código, sobretodo en proyectos grande, su usa UML representa graficamente todos los objetos y las relaciones que existen entre ellos. 

Principio de ocultación --> atributos ocultos de cada clase, no se debe poder cambiar el estado interno de la clase, pero si del objeto. Desde un objeto no se debe cambiar los atributos internos de cada clase (plantilla, Animal()) se tiene que hacer a tráves de la interfaz, que tiene efecto en cada objeto particular.

Usar verbos en funciones: isdigit(), setTime(), printUniversal()





