Problemas de hacer un bucle, consultando un dato todo el rato, consume muchos recursos. (por ejemplo alarma de incendios, que tiene que checkear todo el rato la temperatura). Si solo tenemos 1 hilo, el main, no podemos hacer esto ya que consume toda la hebra. Necesitariamos un hilo especifico para esta tarea. Otro ejemplo de otro hilo, sería implementar otro en la interfaz gráfica. 

Surge otro problema, aparte de los hilos, que es la frecuencia de la consulta. Cuando tu defines un bucle, la CPU trabaja a toda su capacidad. Para evitar esto, y bajar la frecuencia de consulta, se usa un .sleep(x) para que pare la ejecución durante x segundos. Otra solución mas versátil, usar Callbacks() --> es una función que se subscribe a un evento (se queda a la espera de un evento)

Usar punteros dinámicos en los datos de los sensores, es decir un puntero que apunte a un array que sepas donde empieza la memoria, pero no donde acaba.

Dashboard --> comprueba en la base de datos 
Implementar servidor como intermediario entre dashboard y base de datos.
Si son punteros (los atributos) entre clases padres e hijas se suelen poner protected, para que los hereden las clases hijas. Por normal general se suelen usar atributos privados y se acceden a los atributos privados de la clase padre mediante setters y getters.

int *hola --> puntero tipo int (es decir apunta a un int) y si quieres que sea dinámico (es decir que no sabes cuándo acaba) lo inicializado con new(). Luego hay que liberar la memoria.