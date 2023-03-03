* Viendo el contructor de clases y el destructor, ejemplo del Time.h y Time.cpp. Ver ejemplos de como se compila y ejecuta.

* Si defines los métodos en el fichero .h --> como en la clase Count.h, el compilador decide si, sustituir las funciones de la clase o simplemente va en código de ejecución a la función correspondiente (invocar el código). Para diferenciar estos casos se puede ver en el tamaño del ejecutable. Normalmente se sustituye por el código, si definimos los métodos en el .h. En la clase Time.h simplemente están las cabeceras de las funciones e invocará el código cuando llegue a la función chekeando el archivo Time.cpp. Realmente el compilador decide qué es lo mas óptimo (no hay cambio de contexto, es decir, llamadas al sistema etc. Lo único que se ejecuta es tu programa). Todo depende del tipo de restricción, si tenemos una limitación de memoria nos interesa NO hacerlo con definiciones "inline" (definir los métodos en el .h) porque el código se vuelve mas grande ya que se sustituye en el main.cpp.

* El puntero tipo Count "counterPtr" que apunta a la dirección de memoria de counter, la referencia es menos común (y lo entiendo menos). Para acceder al contenido con punteros se usa la flecha "->" y usando referencia se usa el ".". Otra manera es usar el atributo de la propia clase definida tipo Count, invocando al método definido en la clase.

* Existe un único objeto y se accede desde diferentes puntos para modificarlo, con la dirección de memoria. Hay varias maneras de hacerlo, en el ejemplo de Count, se hace con la dirección de memoria (la de puntero y la de referencia) o con el atributo de la clase (en el primer caso). Normalmente no se suelen hacer copias de un objeto. 

* Se recomienda poner valores por defecto para que no pase lo que me pasaba al principio con los números locos que cogía de la basura, como se hade en el ejemplo b) de las transparencias que es poner (int = 0, int = 0, int = 0) en el .h y el .cpp usas los valores que hemos definido. 

* ejemplo create and destroy --> cuando se usa de forma implicíta el constructor y el destructor. Primero se invoca la varibale global (fuera de main). Creamos una copia que es igual para todo el mundo --> sobrevive hasta el final porque es una copia para todo el mundo excepto la global porque esta fuera de main. Esta es la forma "natural" de destrucción de variables y de forma implícita se usa el destructor aunque no lo llamemos. DEstructores solo hay 1 y sin argumentos el conctructor puede haber varios y pueden recibir argumentos. Cuando nuestra varibale deje de tener vida, se invoca el destructor de forma implícita. Nos va a hacer falta el destructor (porque ahora no hacía falta) cuando definamos un artibuto de forma dinámica con "new".

* exit o return --> lo normal es usar un return. Hacer un exit es muy abrupto. 

* La gracia de definir atributos privados es no poder acceder a ellos, salvo por métodos. Hacerlo por referencia esta mal








