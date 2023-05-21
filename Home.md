¡Bienvenido a la wiki de twQ103_2223-g_a_i_a!

### LOGO
![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/logo.png)

El objetivo de GAIA es crear un programa accesible para todos los públicos que permita mostrar a todas las personas información y conocimientos básicos sobre los distintos parámetros del agua. A su vez, con este programa podrán conocer los distintos barrios de Madrid.

### DIAGRAMA DE FLUJO
![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/diagrama%20flujo.png)

### PRESENTACIÓN DE NUESTRO PROGRAMA
Al comienzo del programa, se mostrará un banner con el nombre de nuestro proyecto

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/banner%20gaia.jpg)

Se imprimirá gracias a la función `void printfBanner()`


A continuación, el programa indicará que se debe registrar un usuario y una contraseña para poder empezar a usarlo. Para ello utilizaremos la función `int userRegister(char *usuario, char * contrasena)` que tiene como parámetros de entrada tipo char un usuario y una contraseña.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/menu%20registro%20de%20usuarios%20usuario.jpg)

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/menu%20registro%20de%20usuarios%20contrase%C3%B1a.jpg)

Ese usuario y contraseña se guardarán en un fichero y aparecerá en la pantalla una confirmación de esto.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/guardado%20de%20uusarios%20fichero%20usuarios.txt.jpg) 

Posteriormente el programa pedirá un  usuario y contraseña para poder iniciar sesión y acceder a todos los datos.
Debemos introducir el mismo usuario y contraseña que hemos registrado previamente en el menú de registro de usuarios. La función `int authenticateUser(char *usuario, char *contrasena)` se encargará de ello, devolviendo un 1 en el caso de que las credenciales sean válidas y concediéndote el acceso al programa.
Si el usuario y la contraseña no coincide con lo anteriormente registrado se devolverá por pantalla que el usuario y la contraseña introducidas no es válido.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/usuario%20y%20contrase%C3%B1a%20invalidos%20menu%20inicio%20de%20sesion.jpg)

Por el contrario, si el usuario y la contraseña coinciden, el usuario habrá iniciado sesión correctamente y el programa le dejará acceder a todos los datos de los distintos barrios que están registrados dentro de el mismo. Comienza el programa introduciendo los datos ya registrados previamente y se ejecuta la funcion `void startingMenu(char * usuario, char * contrasena)` donde ya introduciremos los datos correctos para empezar.
 
![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/usuario%20y%20contrase%C3%B1a%20correctos%20menu%20inicio%20de%20sesion%20.jpg)
    
Una vez el usuario ha podido acceder al programa introduciendo las credenciales correctas, se mostrará un menú con los distintos barrios y debe elegir cual de ellos es sobre el que quiere consultar información. Se le dará a elegir entre Atocha, Embajadores, Malasaña o Lavapiés, así como una opción para volver al menú principal. Tanto el menú de opciones como el fichero que se abre después se ejecutan con la función `int selectZone(char * nombreZonas[], char * archivoZonas[], struct TDistrito * zona)` tiene como uno de los parámetros el vector de tipo estructura TDistrito, que contiene todos los parámetros del agua. Esta función muestra el menú con las opciones y abre y muestra el fichero seleccionado.
 
![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/barrios%20disponibles%20para%20consultar%20datos.jpg)

Una vez seleccionado el barrio, el programa automáticamente imprime por pantalla el fichero con todos los datos para que el usuario pueda verlos. Además le dará la opción de elegir que tipo de operación desea realizar con estos datos del fichero. Las diferentes opciones disponibles son conocer los valores máximos, mínimos o la media así como información acerca de los parámetros. Tanto las operaciones a realizar con los diferentes parámetros del agua como la información, se han llevado a cabo cada uno con su correspondiente función, por ejemplo, `float mediaDe(struct TDistrito * zona, int parametro)` que calcula la media de un parámetro. También se incluye una opción para salir en este paso.
En este caso pondremos que el usuario elige información acerca del parámetro.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/ejemplo%20atocha%2C%20fichero%20y%20seleccion%20de%20opcion.jpg)

Una vez seleccionada la operación, el programa pide al usuario indicar sobre cual de los parámetros se quiere realizar. En este caso pondremos que el usuario elige pH.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/seleccionada%20opcion%20y%20seleccion%20parametro%20a%20medir.jpg)

El resultado se mostrará por pantalla.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/info%20ph%20y%20return%20a%20seleccion%20de%20opcion%20atocha.jpg)

Después el programa volverá al menú de selección de operación para que el usuario pueda continuar consultando otros aspectos de los distintos parámetros o seleccione la opción de salir al menú de selección de barrio.

Si el usuario desea realizar otra operación volverá a seleccionar la opción deseada y después se le dará a elegir el parametro sobre el que quiere realizar dicha operación.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/operacion%20media%20atocha.jpg)

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/media%20coliformes%20atocha.jpg)

Si el usuario desea salir de este barrio elegido y consultar otros barrios podrá seleccionar la opción de salir y se le devolverá a la pantalla de los barrios disponibles.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/s%20salir.jpg)

Para consultar otros barrios solo tendrá que seguir el mismo procedimiento que se ha ido mostrando hasta ahora.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/lavapies.jpg)

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/malasa%C3%B1a.jpg)

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/embajadores.jpg)

Para finalizar el programa el usuario sólo deberá seleccionar la opción de salir, tanto en el menú donde se muestran todos los datos de cada barrio [s] como en el menú donde se muestran todos los barrios disponibles [0].
Haciendo esto, el usuario habrá terminado de utilizar el programa y este saldrá de la última pantalla automáticamente.

![](https://github.com/aigora/twQ103_2223-g_a_i_a/blob/master/Imagenes/final%20programa.jpg)



