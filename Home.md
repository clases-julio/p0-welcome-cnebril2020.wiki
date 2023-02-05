Welcome to the p0-welcome-cnebril2020 wiki!

# Ampliación de Sistemas Telemáticos

## Clase 3 de Febrero 2023

comandos aprendidos --> gedit README.md, git clone https://cnebril2020@github.com/clases-julio/p0-welcome-cnebril2020, git status --> si sale algo sin seguimiento lo podemos añadir con --> git add "nombre del archivo" o "*" --> para confirmar los cambios hacemos un git commit -m "funcionalidad nueva"(cuando ya he puesto las cosas en seguimiento). Si no estuviese en seguimiento hariamos un gt commit -a (amen). consejo con github --> leer. Cuando estas adelantado a lo que hay en la nube, realizar un git push --> pongo el TKN. En este caso el git push ha fallado ¿Por qué? partir de un master modificado a posteriori de tu modificacion. Si permite la fusión (merge) es que GitHub lo puede solucionar solo, en caso de que esto no este disponible --> crear otra carpeta de trabajo, donde vuelves a clonar el repositorio, e intento meter todas las modificaciones anteriores (fusión manual) Cuando he hecho varias modificaciones (borrar, modificar...) se suele hacer el git commit -a. Te despliega un editor de texto "vim" o el que sea, añades un comentario y lo sube. gitHub ignora las Carpetas vacías (problema) --> solución para esto: crear un archivo vacio "touch .aa".

Si has hecho varias modificaciones se puede hacer sin el amen --> se puede hacer manualmente, es decir, git rm para sacar del seguimiento un archivo y git add para añadir al seguimiento.

archivos compilados --> no se meten en seguimiento. Los codigos se compilan en cada maquina, para que subir un compilado si lo vas a volver a generar. Se puede dejar sin seguimiento a alguenos archivos, en este caso, el compilado ".o" (como los archivos en c).

git clone https://github.com/clases-julio/p0-welcome-cnebril2020 pc0 --> te renombra el prompt a "p0" (probar)
