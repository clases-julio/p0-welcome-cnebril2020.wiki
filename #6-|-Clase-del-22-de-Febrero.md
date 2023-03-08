# Introducción a la práctica relacionada con → UML

Probablemente la práctica mas importante del cuatrimestre, aunque no se exija programar. Uno de los objetivos principales es conseguir una visión global de la programación, es decir, orquestar bien las relaciones de los objetos entre si y , por supuesto, definir bien estos mismos.

## Ejemplo propuesto en clase
<div align='center'>
<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/s2TSRN7f/ejemplo-UML.jpg' border='0' alt='ejemplo-UML'/></a>
</div>

Tipos de **CLASES**:
1. Clase simple: clase normal explicada con mas detalle en un post previo, puedes acceder [aquí](https://github.com/clases-julio/p0-welcome-cnebril2020/wiki/Clase-del-17-de-febrero#poo-un-poco-mas-en-detalle-en-c).
2. Clase abstracta (letras en cursiva): se trata de una clase vacía, se usa para que se respete la interfaz. Ejemplo: El aire acondicionado de un coche o de una habitación son los dos → tipo AireAcondicionado, aunque internamente, sus circuitos internamente son muy diferentes. El hecho de que tengan las mismas instrucciones, es decir, métodos públicos, es decir, la interfaz, es lo que hace que una clase abstracta sea necesaria.

Familia de las **FLECHAS**:
1. Rombo relleno: si como poco va a contener uno obligatoriamente. Ejemplo: la clase Dashboard no tendría sentido sin ningún InfoSensor (No está incluida en la interfaz de flechas, para usarla escribimos → lt=<<<<<-).  Se trata de una relación de composición, la clase dashboard esta compuesta por infosensores, tiene una colección de ellos (al menos uno).
2. Rombo vacío: si tiene sentido la clase sin ningún objeto. Ejemplo: una biblioteca podría llegar a tener sentidos sin ningún libro, es decir, orientada al estudio.
3. Flecha triángulo vacío: la clase hija apunta a la clase padre. Las flechas siempre van hacia arriba, por lo que la clase hija esta posicionada debajo. Ejemplo: un ciclomotor **ES** un vehículo → ciclomotor es la clase hija de vehículo. El verbo **SER** significa herencia.
4. Flecha "mayor o menor que" ("→"): significa **"USA"** (del verbo usar). En términos de implementación son los #include. La clase Dashboard usa Tkinter.
5. Flecha discontinua "mayor o menor que" ("- - >"): implementa esa clase. El CocheAC implementa la clase _AireAcondicionado_

## Instrucciones a tener en cuenta en UML

* Implementar todos los métodos con **verbos** (**get**Data, **display**Vector(), etc.)
* Getters y Setters (métodos para acceder a cada atributo) no se incluyen por lo general, el UML está para clarificar. Solo métodos propios de cada clase.
* La cámara RGB hereda **getDato**, pero lo sobrescribe (overloading) por otra funcionalidad, ya que sus "datos" se conforman en una matriz. Se añade un comentario explicando esta peculiaridad, el color es elección propia aunque se exige un mínimo de coherencia.



