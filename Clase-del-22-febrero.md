# Introducción a la práctica 2 → UML

Probablemente la práctica mas importante del cuatrimestre, aunque no se exija programar. Uno de los objetivos principales es conseguir una visión global de la programación, es decir, orquestar bien las relaciones de los objetos entre si y , por supuesto, definir bien estos mismos.

## Instrucciones a tener en cuenta en UML

* Implementar todos los métodos con **verbos** (**get**Data, **display**Vector(), etc.)
* Getters y Setters (métodos para acceder a cada atributo) no se incluyen por lo general, el UML está para clarificar. Solo métodos propios de cada clase.

## Ejemplo propuesto en clase

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/66dTNPdr/ejemplo-UML.jpg' border='0' alt='ejemplo-UML'/></a>

- rombo relleno: si como poco va a tener uno de algo. Biblioteca contiene un conjunto de libros --> podría llegar a tener sentido una biblioteca sin libros (para estudio) --> por lo tanto usaremos el rombo vacío. (para usar el rombo relleno hay que añadir un <)

- La clase dashboard no tendría sentido que existiese sin ningun infosensor --> se implementa con el rombo relleno. (es como la barra laetral de linux)

- Relación de composición: la clase dashboard esta compuesta por infosensores. (es decir tiene al menos uno) --> tiene una colección de infosensor (la clase Dashboard)

- Flecha: herencia, las clases hijas siempre debajo de la padre. Las flechas siempre van hacia arriba (la flecha de herencia nunca va rellena)

- Un ciclomotor ES un vehículo --> ciclomotor clase hija de vehículo. (Si dices un vehículo es un ciclomotor no tiene porqué)

- Si está el verbo "SER" significa herencia. Hay distintos perfiles en los laboratorios: profesores, root, estudiantes pero todos SON usuarios. Todos heredan de la clase Usuario(). 

- Dato: atributo en la clase padre de los sensores.

- Flecha normal significa "USA"(del verbo usar): en terminos de impelementación son los #include. La clase Dashboard usa Tkinter

- Clase abstracta: clase vacía. Se usa para que se respete la interfaz. El cómo usar el aire acondicionado en un coche que en una habitación es la misma, es decir, la interfaz pero cómo son internamente (el cableado) son muy diferentes. Para relacionar clases que, en esencia son lo mismo, pero en realidad son diferentes: se usan las clases vacías. VEr ejemplo de aire acondicionado

- Flecha discontinua: implementa esa clase.

- La cámara RGB cuando hereda getDato pero lo sobreescribe por otra cosa ya que sus "datos" se conforman por una matriz de datos. Se pone una cajita explicando esta pecularidad (con note en UML --> color el que te parezca conveniente (rojo si quieres que se respete si o si))

- En el usuario invitado se sobreescribirian ciertos métodos para que cumpliese con tu implementación.

