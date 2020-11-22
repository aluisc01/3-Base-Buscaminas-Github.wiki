# MANUAL DE INSTALACION

Para crear el ejecutable desde Visual Studio Code deberemos seguir los siguientes pasos:

**1.** Introduciremos todas las clases en una carpeta con el nombre que queramos pongamos que llamamos a la carpeta "paquete"(dentro de la carpeta src) y en cada clase añadiremos en la primera linea "package paquete;"

**2.** Crear un manifest.txt a la altura de src que contendrá el siguiente texto

![](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/Manifestwiki.PNG)

**3.** Ahora iremos a VScode y en la sección Java Projects seleccionares la opción de Export jar...

![](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/exportJar.PNG)

**4.** A continuación seleccionaremos la clase donde se encuentra Main

![](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/seleccionar.PNG)


Para jugar a nuestro buscaminas seguiremos estos pasos

 **1.** Tenemos que abrir la terminal del ordenador (Windows+r) escribir cmd y darle a aceptar

 **2.** Ir a la localización del archivo en este caso  MiBuscaminas.jar

 **3.** Escribir java -jar MiBuscaminas.jar

![Ejecutar el juego](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/rutaejecutable.PNG)

# UNA VEZ CREADO EL JAR CREAREMOS EL .EXE

## Pasos a seguir

**1.** Descargar  y abrir el programa launch4j

Si tenemos librerías externas deberemos introducir el .jar de las librerías en la carpeta C:\Program Files\Java\jre1.8.0_271\lib\ext

**2.** Seleccionaremos donde queremos guardarlo con el nombre que queramos y el .exe (imprescindible)

![Ubicacion del archivo](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/DondeGuardar.PNG)

**3.** Ahora seleccionaremos el .jar que ya habremos creado

![Usar el .jar](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/UsarJar.PNG)

**4.** OPCIONAL. Le pondremos un icono (.icon) 

![Seleccion de icono](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/SeleccionIcono.PNG)

Nos debería quedar algo así

![Interfaza launch4j](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/Comoquedarialaunch.PNG)


**5.** Ahora deberemos elegir la version minima de Java Runtime Environment (JRE)

![JRE](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/JREminima.PNG)

**6.** Pincharemos en el engranaje de la parte superior y tendremos hecho nuestro .exe si hubiese algún fallo nos lo diría en la parte inferior.
Ahora si queremos comprobar que funciona pincharemos en el simbolo a la derecha del engranaje y listo

![Play](https://github.com/aluisc01/3-Base-Buscaminas-Github/blob/master/imagenes/play.PNG)

Si queremos abrir la aplicación solo tendremos que pinchar dos veces encima de ella y a jugar.





