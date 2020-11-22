 # Mi buscaminas tiene las siguientes mejoras respecto a la base:

**1.Funcion del click derecho** , si sabemos donde esta una mina y queremos asegurar la celda solo tendremos que pulsar click derecho y la celda se pintara de negro con dos exclamaciones , esto hará que si pulsamos sin querer click izquierda no abramos esa celda y perdamos la partida .Si nos hemos equivocado solo tendremos que volver a pulsar el click derecho y la mina volverá a tener el aspecto de el inicio.
La clase actionBoton implementa también la interfaz MouseListener y le asignaremos en algún método sobreescrito que si el evento es click derecho comprobara el color de la casilla , si es normal la volverá negra y si es negra le pondremos el color inicial.
En la acción por defecto solo comprobamos si la casilla es negra y si es así no hará nada.

**2. Cronometro.** 
En la esquina superior izquierda he añadido un cronometro que cuenta el tiempo que tardamos en terminar la partida , no empieza a contar hasta que hemos preparado la configuración de la partida.
Esta mejora se ha realizado gracias a un ejercicio propuesto por el profesor , es una panel que extiende de runnable por lo que podemos añadirle un hilo que ira contando los segundos

**3. Mostrar todas las minas al final de la partida.**
Cuando terminemos la partida por el motivo que sea , se pondrán en naranja todas las celdas que contengan una mina para no quedarnos con la curiosidad de cuan cerca hemos estado de la victoria o de la derrota.
Simplemente hemos puesto una condición al final de la partida en la que si la celda es una mina se pondra de color naranja y cambiaremos el texto de la celda

**4. Apertura de las casillas colindantes a una celda sin minas alrededor.**
Cuando pulsemos un celda y no tenga minas alrededor , abriremos todas las celdas que tiene a su alrededor , si esta en contacto con otra casilla vacia también sus celdas de alrededor.
Esto lo hemos hecho con un método en el cual se recorre las celdas que la casilla tiene alrededor y autogeneraremos un click en ese botón para volver al método actionPerformed , si tienen minas cerca simplemente la abriremos , si es cero volveremos a este método y así hasta que tengamos todas las celdas despejadas.

**5. Configurador de partida** , es un Dialogo en el cual le preguntamos al usuario las cifras con las que queremos jugar . Si hubiese algún error en la entrega de datos se jugaría con la configuración por defecto (10x10 y 20 minas).
Un dialogo propio con dos FormattedTextField en los que el usuario solo puede introducir números, si por ejemplo introduce un numero de minas mayor que el numero de celdas se jugaría con la configuración por defecto. En este configurador puedes introducir cualquier cifra para el lado pero el máximo con el que jugaremos será de 50 para evitar errores en la interfaz. Cuando tengamos lista la configuración y le demos e Aceptar empezara el juego y el cronometro se pondrá en marcha



Muchas gracias por su atención!