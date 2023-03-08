Damos comienzo a la practica 4. Se trata de implementar en código el esquema UML, instanciando las clases y definiendo los métodos (sin hacer la funcionalidad). Con C++ puedes acceder a zonas de memorias que no son tuyas, son del sistema operativo, esto causa diferentees tipos de problemas. RUST soluciona este tipo de problemas, siendo uno de los lenguajes punteros en la actualidad.

Cuando compilas, generas un ejecutable con memoria dinámica, que son las variables que declaras en tiempo de ejecución. Hay otro tipo de memoria, la estática, donde se guardan todos los objetos creados en el código. Es un espacio fijo donde se guardan los objetos, al usar:

* MiClase *p; --> es un puntero, una referencia, que apunta al objeto "MiClase()" // creas un objeto en memoria

Cuando usas "p = new MiClase()" se comporta de la misma manera que el objeto anterior, pero se almacena en memoria dinámica, la cual la gestionas TU. En lenguajes como C++ hay que llamar al destructor a mano, aunque en otros lenguajes como JavaScript tienen implementado un recolector de basura (garbage colector) y los elimina de forma automática. Cuando el puntero se pierda, se vuelve un objeto inalcanzable y el propio lenguaje se encarga de eliminarlo, en caso de JavaScript o Python. RUST soluciona este problema eliminando los objetos inalcanzables de forma óptima, por lo que es mas rápido que JavaScript y Python (resumiendolo).

Para acceder a un atributo instanciado (MiClase m;) o creado de forma dinámica (p = new MiClase()), realmente se accede mediante métodos pero, si quieres acceder de forma "sucia" se haría usando "p->a=7" en vez de "(*p).a=7".

Para saber si crear un objeto de forma dinámica o de forma estática tienes que discriminar dependiendo de los requerimientos. Por ejemplo en las prácticas sería interesante hacerlo de forma dinámica porque no se sabe el número de sensores exacto, ya que se pueden añadir sobre la marcha.  En general se suele usar en dinámico porque no se suele saber la demanda. Aunque la memoria dinámica sea más rápida su problema principal es la gestión de memoria.

Te instancias "MiClase *p;" (puntero de tipo MiClase que apunta a la dirección de memoria de MiClase())
Si quieres crear una función "void buscarElemento (MiClase m) {.." para buscar un elemento dentro de un array de ese tipo de elementos, esa función no sería óptima ya que se produce un cambio de contexto. Si se pasa así, sería paso por valor, y se produce una copia del objeto lo cual no siempre funciona y es muy lento. En realidad se haría "void buscarElemento (MiClase &m)". Si quiero usar la función se usa "buscarElemento(p)", p--> YS ES UN PUNTERO. Yo me encuentro en main() y cuando me encuentro con "buscarElemento(p)" cambio de contexto, a la propia función "void buscarElemento(MiClase &p)" que espera recibir una dirección de memoria ("&p") y la asigna a "p" (la función te indica que "p" es una dirección de memoria. En el fondo se hace lo mismo, se copia la dirección de memoria, pero se copia lo importante: la dirección de memoria.

Si te instancias la clase "MiClase m" y le quieres pasar la referencia de "m" la manera seria usar "&m" porque le pasas la dirección de memoria de "m".

Si te instancias la clase "MiClase &c" --> no tiene sentido.

Otro caso: "void miMetodo() this->a=8" con "this" estas autoreferenciando a tu propio objeto, es decir, que tienes un atributo "a" que ahora vale 8. Esta bien, éticamente, hacerlo porque estas dentro del objeto en un método propio. "this" es una referencia al objeto actual, en realidad, el compilador hace esto: "void miMetodo(this)", el objeto va a mirar dentro de si mismo, lo recorres, y te posicionas en "a" para cambiar el valor. Si no usas el "this" dentro del cuerpo de la función ("a=8"), el compilador interpreta que es un atributo tuyo y lo reasigna. En cambio si defines una variable nueva "int a;" y le asignas otro valor "a=8" el compilador te da un error de redefinición.
Cuando tu haces "m.miMetodo()" en realidad, el compilador usa, "miMetodo(m)" y usa el "this" como "m", en este caso concreto "&m" (ya que hemos instanciado la clase como MiClase m;)





