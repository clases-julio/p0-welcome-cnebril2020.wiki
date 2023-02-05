# Clase 3 de Febrero 2023

## Primeros pasos en GitHub

En esta clase nos iniciamos en el entorno de GitHub, cubriendo algunas de sus herramientas y útiles comandos que nos acompañaran hasta el fin del cuatrimestre. Vamos a empezar con los comandos básicos de trabajo en los cualquier repositorio de GitHub estándar:

| Command | Description |
| ------ | ----------- |
| `git clone <url del repositorio>` | Hacemos una copia local del código en la nube. De esta forma podemos editar el código fácilmente sin depender de conexión a internet.  |
| `vim README.md` | Usamos cualquier editor de textos (en este caso "vim") para modificar lo que seria nuestra piedra angular del repositorio: **README.md**. |
| `git status`  | Conseguimos saber si queda algún archivo por introducir en el seguimiento (documento creado recientemente) o algún otro cambio que hayamos realizado. |
| `git add <nombre del archivo>` | Introducimos en el seguimiento un archivo. |
| `git commit -m <comentario>` | Confirmamos los cambios una vez hemos introducido los archivos en seguimiento. |
| `git commit -a`  | Confirmamos todos los cambios sin necesidad de hacer seguimiento a ningún archivo. |
| `git push` | Actualizo los cambios en la nube. GitHub te pedirá tu contraseña, en realidad, se refiere al **token**. |
| `git pull` | Actualiza los archivos locales al último *commit* del repositorio subido en la nube. |

## Problemas y/o comentarios.

* Normalmente `git push` nunca fallará si somos los únicos que estamos editando un único repositorio pero a veces, como nos paso en esta misma clase, el comando falló...¿Por qué? En este caso la incidencia la causo intentar subir un archivo local el cual no estaba actualizado con la rama master, es decir, la que se encuentra en la nube. Si se permite la fusión (merge) es que GitHub lo puede gestionar de forma independiente, en caso contrario, tendríamos que fusionar los contenidos manualmente. Otra solución es realizar un `git pull`.

* GitHub ignora las carpetas vacias, lo cúal puede ser un problema en ciertas ocasiones. Para solucionarlo podemos crear un archivo vacío --> `touch .aa`

* Los archivos compilados no se incluyen en el seguimiento. Los códigos se compilan en cada máquina ya que puede haber variaciones en el comportamiento dependiendo diversos factores como el sistema operativo. No nos tiene que asustar que el `git status` nos indique que hemos dejado estos archivos sin seguimiento ya que, en este caso, es lo que queremos.

* `git clone <url del repositorio> <"X">` --> renombra la carpeta a **X**.
