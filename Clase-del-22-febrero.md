- Interfaz de usuario: no se exige pero estaría bien hacerlo.

- Practica mas importante para ser analista --> tiene el código en la cabeza: crea y relaciona todos los objetos

- Silla --> no lo vemos como un conjunto de cuatro patas y un respaldo, lo vemos simplemente como una silla.

- Métodos tienen verbo.

- getters y setters no se ponen por lo general, el UML está para clarificar. Solo métodos propios de cada clase.

- get y set por cada atributo (generalmente)

- Métodos protegidos: métodos públicos solo para las clases hijas. Si los atributos son privados, las clases no heredan los atributos.

- Herencia: en vez de crear una clase desde 0 heredas el codigo de una clase padre, ahorrando código.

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

