# Movement System

El sistema de movimiento por tiles consiste en, como dice su nombre, en desplazarse por tiles. Tendremos un teclado con el que nos moveremos (WASD) y un ratón, para interactuar con los objetos y la UI.

Movimiento: Cuando el jugador presione una de las teclas de movimiento, se desplazará en la dirección a la que mire la cámara.
No puede desplazarse durante el “Modo observar” (visto en el apartado de cámara, justo abajo).

## Cámara: 

La rotación de la cámara  en los ejes 0º,90º,180º y 270º. (Ej: “[Grimrock 2](https://www.youtube.com/watch?v=TY8Wgro9iSg)”).
Modo observar: En este modo, se desactiva la UI y podrá rotar la camara de forma libre con el raton. Luego la UI se vuelve a centrar en el eje más cercano.
Rango de visión: El jugador debe ver la tile completa que tenga delante.

![](https://user-images.githubusercontent.com/17148658/36545886-3cb8e1c4-17ea-11e8-90e8-f2115dc57612.gif)

## Controles: 

* Mirar: Para cambiar entre los diferentes ejes de rotación el jugador tendrá las teclas Q y E.
* Q: Rotara en el sentido al contrario de las agujas del reloj(si comenzara en 0º, iria en este orden -> 0º,90º,180º,-270º).
* E: Rotara en el sentido de las agujas del reloj (si comenzara en 0º, iria en este orden -> 0º,-270º,180º,90º).
* Modo observar: Para activar el modo observar el jugador utilizara la Redonda del ratón.
* Right click: Rotara la cámara en 360º, y si deja de pulsar la camara tendría que volver a los ejes de rotación (0º,90º,180º,-270º). Por ejemplo si el ángulo de la cámara está en 98º, la cámara volverá al ángulo que está más cerca que seria 90º. Se aplica en los ejes X e Y.


## Movimiento del personaje: 

Movimiento básico de cualquier juego en el WASD.
* W: Para que el jugador se mueva de frente 1 tile.
* A:  Para que el jugador se mueva hacia la izquierda 1 tile.
* S:  Para que el jugador se mueva hacia atrás 1 tile.
* D:  Para que el jugador se mueva hacia la derecha 1 tile.

Clic izquierdo: El jugador podrá seleccionar los objetos que encuentre por el suelo, además de que podrá hacer clic sobre los elementos de la UI.

Característica Principal: Copia el sistema de movimiento que el Grimrock 2 que funciona por cuadricules y el personaje se mueve por ellas de una en una.

![](https://i.gyazo.com/9892ed702383b9e91670bc308f92e765.gif)

