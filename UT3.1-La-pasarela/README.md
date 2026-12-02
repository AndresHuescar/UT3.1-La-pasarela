UT3.1 · La pasarela

Proyecto de Godot 4.7. La escena es laboratorio.tscn y el movimiento del jugador está en jugador.gd.

Resumen
	
Qué hice y dónde	Cambié frenado en jugador.gd (línea 5), que es la propiedad Frenado del nodo Jugador en el Inspector. No toqué ningún otro valor.
Parámetro inicial → nuevo	frenado: 110 → 700
Qué esperaba	Que el personaje dejara de patinar al soltar la flecha. Con 110 tarda unos 2,5 s en pararse desde la velocidad máxima y recorre unos 356 px; con 700 debería pararse en unos 0,4 s y unos 56 px. Esperaba poder pararme cerca del borde sin caerme, aunque también que el salto se quedara corto si soltaba la flecha en el aire, porque el frenado también actúa en el aire.
Qué ocurrió en A (110)	En los 2 primeros intentos llegué a la meta sin problema. En los 3 intentos de la comparación me caí al hueco 1 vez.
Qué ocurrió en B (700)	Llegué a la meta sin problema. Me caí al hueco 1 vez de 3, igual que con 110.
Qué dejaría y por qué	700. En caídas salió igual y con 700 llegué a la meta sin problema. Además, según el cálculo, se para en unos 56 px en vez de 356, así que es más fácil decidir dónde te paras antes de saltar. Favorece a un jugador que quiere controlar con precisión dónde se coloca.
1. Primeros intentos (sin cambiar nada)
Intento	Qué intentaba hacer	En qué punto tuve que corregir	Qué hizo el personaje
1	Cruzar al otro lado: correr hacia la derecha y saltar el hueco	No tuve que corregir	Llegó a la meta
2	Repetir el mismo recorrido	No tuve que corregir	Llegó a la meta
2. Por qué elegí frenado

En jugador.gd la velocidad horizontal se calcula así:

gdscript
var cambio := aceleracion if direccion != 0.0 else frenado
velocity.x = move_toward(velocity.x, direccion * velocidad_maxima, cambio * delta)

Cuando no pulso ninguna flecha, el personaje pierde frenado píxeles por segundo de velocidad cada segundo. Con 110 frena más despacio de lo que acelera (aceleracion = 190), por eso desliza tanto. Además, esa línea se ejecuta también en el aire, así que el frenado afecta al salto.

Antes de probarlo calculé con las fórmulas del script lo que debería pasar:

	A: frenado = 110	B: frenado = 700
Tiempo en pararse desde la velocidad máxima (280 px/s)	2,5 s	0,4 s
Distancia que desliza al soltar	~356 px	~56 px
Hasta dónde puedo correr antes de soltar sin caerme	la mitad de la pasarela	casi el borde
Si suelto → justo al saltar	el salto apenas se acorta	se frena en el aire y cae al hueco
Si suelto → al aterrizar	sigue deslizando y se pasa la meta	se para antes de la meta
3. Comparación A/B

Hice las dos versiones en las mismas condiciones:

Salida: la posición inicial del jugador (pulso R antes de cada intento).
Recorrido: mantengo → desde la salida, suelto para pararme lo más cerca posible del borde, salto y voy a la meta.
Intentos: 3 con cada versión.
Cambio de versión: solo cambio la línea 5 de jugador.gd (110 o 700).
Versión	Intentos	Caídas al hueco	Cómo fue
A (frenado = 110)	3	1	Me caí una vez al hueco
B (frenado = 700)	3	1	Llegué a la meta sin problema; me caí una vez al hueco

¿Coincidió con lo que esperaba? En parte. Esperaba caerme menos con 700, pero en 3 intentos me caí las mismas veces con los dos valores. Con tan pocos intentos la diferencia no se nota en las caídas; se nota más en cómo se para el personaje.

4. Con qué valor me quedo

Me quedo con 700. En mis intentos las caídas salieron igual (1 de 3 en cada versión) y con 700 llegué a la meta sin problema. Lo que cambia es el control: con 110 el personaje sigue patinando unos 356 px después de soltar, y con 700 se para en unos 56 px, así que puedo colocarme donde quiero antes de saltar. Favorece a un jugador que quiere precisión al pararse cerca del borde. Lo malo es que, si suelto la flecha en mitad del salto, el personaje se frena en el aire y el salto se queda corto.

5. Cómo repetirlo
Abrir el proyecto en Godot 4.7 y la escena laboratorio.tscn.
En jugador.gd, línea 5: @export var frenado: float = 700.0 (también se ve en el Inspector seleccionando Jugador → Frenado).
Versión A: 110. Versión B: 700.
F5 para ejecutar. ← → para moverse, Espacio para saltar, R para reiniciar.
