![](https://raw.githubusercontent.com/CuriosoInformatico/iconmod/master/icon.png)

El modo de Scripting o el modo OneLiner es un modo hecho aposta para realizar poder realizar Scripts que cambien muchísimos iconos del tirón. O escribir en una sola línea la acción de cambiar un icono si necesidad de un modo interactivo.

Este modo tiene una contrapartida y es que necesitamos saber el nombre completo de la aplicación. 
Para acceder a la ayuda escribimos en la terminal: iconmod, o, iconmod -h, o iconmod --help. 

El resultado será un menú similar a este:

IconMod 1.2 

-s | --search 		Search an application

-i | --icon    		Search    an    icon

-v | --version 		Show	 the  version

-g | --guided 		Guided           mode

-h | --help   		Show    this     help


Example of use to change an icon:
iconmod -s firefox -i /home/user/downloads/icon.png

Este menú nos da un ejemplo de uso para la aplicación de firefox. En este modo para agilizar la tarea se ha suprimido el hecho de tener que escribir el nombre del fichero completo: "firefox.desktop" como en el modo guiado, aquí solo hay que escribir "firefox" y el programa automáticamente le añadirá la extensión ".desktop" a la hora de hacer las búsquedas de si la aplicación existe.

Para usarlo siempre deberemos llamarlo como superusuario o root. Por lo que si no estamos logueados como root deberemos escribir lo siguiente en caso de que tengamos privilegios: 

sudo iconmod -s firefox -i /home/user/downloads/icon.png

sudo: es para realizar tareas administrativas. Nos da poderes de superusuario. Nos pedirá la clave
iconmod: es el nombre del programa, lo ejecutamos escribiendo iconmod en la terminal
-s o --search: estos modificadores nos sirven para indicarle a iconmod el programa a buscar.
-i o --icon: estos modificadores le indicarán a iconmod el nuevo icono a usar en el programa seleccionado. 
-v o --version: estos modificadores mostrarán las versión de iconmod
-g o --guided: arrancará el modo guiado. (Ver Modo Guiado en la Wiki)
-h o --help: mostrará la ayuda
