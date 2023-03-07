# Introducción a POO 
## ¿Que es la programación orientada a objetos?

Para responder esta pregunta, primero tenemos que repasar que es la programación estructurada. La programación estructurada es, básicamente, la forma habitual de programar, es decir, se sigue el flujo de ejecución secuencialmente marcado por el **puntero de cola** (PC). Todo el código forma parte del main y se sigue el orden establecido (de arriba a abajo) consultando las funciones pertinentes en cada caso.

Ahora sí, la Programación Orientada a Objetos, con siglas POO, es un paradigma distinto de programación en el que se pretende abordar el problema de una forma mas intuitiva para los humanos. Nosotros pensamos en sillas no en conjuntos de respaldos y patas, es decir, pensamos en **objetos**.

## ¿Que paradigma de programación elegimos?

Para saber que tipo de programación hemos de usar en un problema u otro, tenemos que saber los requisitos específicos de este mismo, por ejemplo:
1. Si queremos que nuestro programa sea mas óptimo y con bajo uso de memoria --> usaremos C o C++<sup>[1](#referencias)</sup> (al ser lenguajes de bajo nivel, el compilador tiene que hacer menos traducción a la CPU, es decir, el código del programador se diferencia menos del código ensamblador.)
2. En cambio si queremos un acercamiento al problema mas intuitivo, en general, se usaran lenguajes como java<sup>[2](#referencias)</sup> o C++ donde el uso de objetos facilita la vida al programador. 

## POO un poco mas en detalle, en C++.

Para indagar mas en la materia hay que distinguir muy bien entre una serie de conceptos clave para la POO:

| Concepto | Descripción | Ejemplo |
| ------ | ----------- | -----|
| **Clase** | Plantilla sobre un tipo de dato. Es como un ```struct``` en C. Tiene atributos particulares y métodos para operar con ellos. | Persona() |
| **Objeto** | Es un tipo de un clase específica. | Carlos --> es tipo Persona() |
| **Atributo** | Características de una clase, pueden ser de cualquier tipo, incluso una clase. | Una Persona() tiene nombre, edad, dni y puede ser Profesor() |

* En los objetos hay que tener claras las características generales y los específicos de cada objeto. Por ejemplo el objeto "Carlos" de tipo Persona() contiene diferentes atributos: nombre, edad... y "Julio" puede ser otro objeto de tipo Profesor() con características especificas como puede ser departamento, asignaturas... (aunque los dos son Persona(), ya que Profesor() hereda los atributos de la clase Persona())

* Los atributos de las clases pueden ser:
1. Privados: desde fuera no se pueden ver ni modificar, aunque existen métodos que te permiten acceder a ellos (atributos públicos). Las clases hijas no heredan estos atributos.
2. Públicos: conjunto de métodos que te permiten ver o modificar los atributos. A este conjunto se le llama **interfaz**. Tienen que estar bien definidas para poder comunicarse entre objetos.
3. Protegidos: atributos privados heredados con posibilidad de heredarse por las clases hijas.


##### Ejemplo
En una clase ficticia llamada Animal() existen atributos como el "-color" o las "-patas", donde el "-" significa privado, y existen dos métodos públicos "+getColor()" y "+setColor" (para obtener o modificar el color del animal respectivamente).


## Fundamentos de POO

1. Herencia. Es fundamental para este paradigma de programación, ya que permite heredar atributos de una clase mas general, por ejemplo, Perro() tiene muchas características propias pero en definitiva, se trata de un Animal(). Nos permite reutilizar código y jerarquizarlo todo. Se pueden sobrecargar métodos si es necesario en las clases hijas.
2. Encapsulación. Consiste en hacer un buen A/D (análisis y diseño) donde exista una relación entre los objetos con una cierta jerarquía. La encapsulación pretende no dejar ninguna clase "colgada", es decir, que no tenga nada que ver con ninguna clase implementada.
3. Polimorfismo<sup>[3](#referencias)</sup>. Hay flexibilidad a la hora de tratar con los objetos, es decir, en algún momento determinado nos convendrá tratar a un perro como Perro() y en otro como Animal(). 
4. Principio de ocultación. Los atributos ocultos de cada clase, no se debe poder cambiar el estado interno de la clase, pero si del objeto. Desde un objeto no se debe cambiar los atributos internos de cada clase, se tiene que hacer a través de la interfaz.

## Comentarios 

* Antes de programar detectamos los objetos, que características tienen y la relación que existe entre ellos. Posteriormente definimos las clases con las que vamos a instanciar los objetos en sí. 
* Hacer un buen Análisis/Diseño del problema ahorra mucho tiempo en la implementación.
* UML es un tipo de lenguaje de programación que nos permite obtener una visión global del código, sobretodo en proyectos grandes, donde se representan gráficamente todos los objetos y las relaciones que existen entre ellos. 
* En C y C++ no hay recolector de memoria, es decir, las variables que surgen en ejecución y se guardan en el montón/heap y, en el momento que nada apunta hacia ellas, las tengo que eliminar manualmente. Esto no ocurre, por ejemplo, en java donde si existe un recolector de basura que, automáticamente, lo gestiona independientemente. Las variables de compilación son las que yo defino en el código de mi programa y se guardan en static/data. 

****
##### Referencias
[1] C++ es un lenguaje de programación basado en C, aunque se le añade la implementación de objetos para ser funcional en POO.  
[2] Java y C++ usan clases, de las cuales creamos objetos, no clonación de objetos como python (en python todo son objetos).  
[3] Un ejemplo de polimorfismo sería tener un array de perros (tipo Perro()) y gatos (tipo Gato()) englobándolos como Animales() pero a la hora de usar un método especifico de cada clase, ahí si que se diferencian por ser gatos o perros.


