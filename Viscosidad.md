[comment]: # (Para generar ecuaciones en Latex sin tener que guardar las imágenes, utilizar `https://www.codecogs.com/latex/eqneditor.php`. Abajo de la página se puede copiar el link a la imagen gif seleccionando "URL Encoded")


## 1. Introducción
La aplicación de Viscosidad se desarrolló para el departamento de Química con el objetivo de ilustrar y comparar la caída de un objeto (una canica de vidrio específicamente) en un medio viscoso.  
En el laboratorio, los alumnos utilizan un tubo de casi dos metros de alto, lleno de un líquido viscoso y miden el tiempo desde que la canica entra al líquido hasta que llega al fondo. Con estas mediciones y datos previamente conocidos los alumnos pueden calcular la viscosidad de dicho líquido, y comparar sus cálculos con los de la realidad. La aplicación busca hacer una comparación entre el modelo aumentado y la realidad, de manera tal de tener comparaciones.

## 2. Usabilidad

Una vez abierta la aplicación el usuario debe apuntar con su cámara al código QR que permite comenzar el aumento. Dicho código puede encontrarse [aquí](https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Viscosidad/qr-viscosidad_scaled.jpg). Una vez reconocido aparecerá el aumento como se ilustra en la siguiente captura

<br/>

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Viscosidad/start.jpg" alt=“drawing” width=450>

<br/><br/>

De la interfaz gráfica se pueden observar cuatro elementos importantes. El primero son los cronómetros. El **tiempo real** es el tiempo en que la bola tarda en llegar al fondo desde que comenzó a caer. El **tiempo virtual** es el tiempo en el que la bola atraviesa el primer marcador y llega al segundo.  

Abajo a la derecha se encuentra el botón de **Soltar**. Este botón suelta la bola para dejar que caiga y que comience el cronómetro de tiempo real. Una vez presionado, el botón cambia de texto a **Disponer** para terminar la caída y colocar la bola de nuevo en la posición inicial. La aplicación en este estado queda a la espera de que el usuario vuelva a soltar la bola.

Arriba a la derecha se puede observar una cámara en zoom que sigue a la bola cayendo. Además, se observan las diferentes fuerzas que actúan en la bola y sus magnitudes, junto con la velocidad del momento. Notar que dichas fuerzas sólo se ilustran en esta cámara.

<br/>

<img src="https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/Viscosidad/falling.jpg" width=450>

<br/><br/>

El último elemento es el botón de configuraciones, donde se pueden modificar la altura de los marcadores.

<br/>

<img src="https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/Viscosidad/markers.jpg" width=450>

<br/><br/>

Cuando la velocidad de la bola llega a la velocidad terminal se muestra una etiqueta indicando cuál es dicha velocidad y la altura en donde se detectó. Vale aclarar que la detección de la velocidad terminal no se hace de forma matemática sino que se detecta discretamente si el cambio entre cuadro y cuadro es menor a un valor suficientemente pequeño.


## 3. Teoría física

### 3.1. Diagrama de cuerpo libre
Para cualquier objeto que cae en un líquido viscoso el diagrama de cuerpo libre (DCL) contempla tres fuerzas: el peso, la fuerza de empuje y la fuerza de arrastre ("drag force" en inglés). El diagrama y las expresiones para cada fuerza se ilustran a continuación:  

<br/><br/>

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Viscosidad/viscosidad_dcl.jpg" alt="drawing" width="512">

<br/><br/>

![equation](https://latex.codecogs.com/gif.latex?P%3Dmg)

![equation](https://latex.codecogs.com/gif.latex?F_e%3D%5Crho%20V%20g%20%3D%20g%20%5Crho%20%5Cfrac%7B1%7D%7B6%7D%20%5Cpi%20D%5E3)

![equation](https://latex.codecogs.com/gif.latex?F_a%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20%5Crho_%7B%20%7D%20%5C%20v_y%5E2%20%5C%20C_D%20%5C%20A_%7Bseccion%7D%20%3D%20%5Cfrac%7B1%7D%7B2%7D%20%5C%20%5Crho_%7B%20%7D%20%5C%20v_y%5E2%20%5C%20C_D%20%5C%20%5Cfrac%7B%5Cpi%7D%7B4%7D%20%5C%20D%5E2)  

Algunas variables: _rho_ es la densidad del medio (fluido) en ambos casos; _V_ se refiere al volumen de la esfera; _A_seccion_ se refiere al área de sección del cuerpo, que para el caso de una esfera es el área de un círculo; y _C_D_ se denomina al coeficiente de arrastre.

(Nota aparte: el área utilizada para calcular la fuerza de arrastre no siempre se calcula igual.  Por ejemplo, en el caso de automóviles, el área que se utiliza es la sección frontal del cuerpo, mientras que en el caso de alas de aviones se utiliza el área completa de las mismas. En nuestro caso, utilizamos la sección frontal de la esfera, que resulta en un círculo.)

### 3.2. Coeficiente de arrastre
Ahora bien, el coeficiente CD depende del número de Reynolds, que se expresa como

![equation](https://latex.codecogs.com/gif.latex?Re%20%3D%20%5Cfrac%7B%5Crho%20%5C%20v%20%5C%20D%7D%7B%5Cmu%7D)

donde _mu_ es la viscosidad del fluído. Si se da que dicho número es menor a 1 (en rigor debería ser mucho menor) entonces se puede utilizar la ley de Stokes y expresar que _CD = 24/Re_. En efecto, la fuerza de arrastre nos queda expresada como

![equation](https://latex.codecogs.com/gif.latex?F_a%20%3D%20%5Cfrac%7B24%7D%7BRe%7D%20%5C%20%5Cfrac%7B%5Cpi%20D%5E2%7D%7B4%7D%20%5C%20%5Cfrac%7B1%7D%7B2%7D%20%5Crho%20v%5E2%20%3D%203%5Cmu%20%5Cpi%20Dv)

Para el caso en que _Re >= 6000_ se puede aproximar el coeficiente con la expresión

![equation](https://latex.codecogs.com/gif.latex?C_D%20%3D%20%5Cleft%20%28%20%5Csqrt%7B%5Cfrac%7B24%7D%7BRe%7D%7D%20&plus;%200.5407%20%5Cright%20%29%20%5E2)

### 3.3. Velocidad límite
Se denomina a la velocidad máxima a la que llegará el cuerpo, y se da cuando las fuerzas se equilibran:

![equation](https://latex.codecogs.com/gif.latex?0%20%3D%20P%20-%20F_e%20-%20F_a)

![equation](https://latex.codecogs.com/gif.latex?0%20%3D%20mg%20-%20%5Cfrac%7B1%7D%7B6%7D%20g%20%5Crho%20%5Cpi%20D%5E3%20-%203%5Cmu%5Cpi%20Dv_t)

![equation](https://latex.codecogs.com/gif.latex?%5Ctherefore%20v_t%20%3D%20%5Cfrac%7BD%5E2%20g%20%28%5Crho_s%20-%20%5Crho%29%7D%7B18%20%5Cmu%7D)

donde ![equation](https://latex.codecogs.com/gif.latex?%5Crho_s) es la densidad del cuerpo sólido.



## 4. Resolución numérica
Dado todo el contexto teórico, lo que nos interesa saber es la posición de la bola en función del tiempo. Para ello, el problema se divide en dos partes. Primero, hay que determinar la velocidad en función del tiempo (ya que no podemos deducir la posición directamente de las fórmulas), y luego se integra dicha velocidad para obtener la posición.

### 4.1. Velocidad
Del diagrama de cuerpo libre observamos que

![equation](https://latex.codecogs.com/gif.latex?m%20%5Cfrac%7Bdv%7D%7Bdt%7D%20%3D%20P%20-%20F_e%20-%203%5Cpi%20%5Cmu%20D%20v%28t%29)

con _P_ y _Fe_ conocidas. También es conocida la viscosidad, y la velocidad inicial. Con esta ecuación diferencial aplicamos el método numérico **Runge-Kutta** clásico, o RK4. Dicho método resuelve las ecuaciones diferenciales del tipo ![equation](https://latex.codecogs.com/gif.latex?y%27%20%3D%20f%28t%2Cy%29), conociendo ![equation](https://latex.codecogs.com/gif.latex?y%28t_0%29%20%3D%20y_0) . Se determina un paso _h_ y para cada paso _n_ se calculan los siguientes valores:

![equation](https://latex.codecogs.com/gif.latex?%5C%5C%20y_%7Bn&plus;1%7D%20%3D%20y_n%20&plus;%20%5Cfrac%7B1%7D%7B6%7D%20%28k_1%20&plus;%202k_2%20&plus;%202k_3%20&plus;%20k_4%29%20%5C%5C%20t_%7Bn&plus;1%7D%20%3D%20t_n%20&plus;%20h)

donde

![equation](https://latex.codecogs.com/gif.latex?%5C%5C%20k_1%20%3D%20h%5C%20f%20%5Cleft%28%20t_n%2C%20y_n%20%5Cright%29%20%5C%5C%20k_2%20%3D%20h%5C%20f%20%5Cleft%28%20t_n%20&plus;%20%5Cfrac%7Bh%7D%7B2%7D%2C%20y_n%20&plus;%20%5Cfrac%7Bk_1%7D%7B2%7D%20%5Cright%29%20%5C%5C%20k_3%20%3D%20h%5C%20f%20%5Cleft%28%20t_n%20&plus;%20%5Cfrac%7Bh%7D%7B2%7D%2C%20y_n%20&plus;%20%5Cfrac%7Bk_2%7D%7B2%7D%20%5Cright%29%20%5C%5C%20k_4%20%3D%20h%5C%20f%20%5Cleft%28%20t_n%20&plus;%20h%2C%20y_n%20&plus;%20k_3%20%5Cright%29)

Vale aclarar que para el caso nuestro la variable _y_ sería la velocidad _v_. Iterando la cantidad de veces suficiente se obtiene un array de valores para la velocidad en cada paso. Observar que el paso _h_ es tiempo, de manera tal que la posición _i_  de dicho array corresponde al tiempo _t0 + i*h_ (con _t0_ como tiempo inicial).

Dada la imposibilidad de saber a priori cuántos pasos se necesitan para cubrir el tiempo en el que la bola llega al fondo del tubo, se implementó un método RK4 que itera hasta que la integral de dicha velocidad (la posición) llega a un determinado valor (el fondo del tubo). Esto permite alterar libremente los parámetros del problema y hacer que la bola caiga más lento sin necesidad de ajustar la cantidad de pasos.

### 4.2. Posición
Teniendo los valores discretizados de la velocidad en función del tiempo podemos calcular la posición integrando dicha función. El método de integración implementado es el más sencillo: integración por cuadratura. Básicamente se suma paso a paso la velocidad multiplicada por el valor del paso. El resultado final es la integral de la velocidad en función del tiempo, o en otras palabras la posición de la bola en función del tiempo.



## 5. Estructura del proyecto

### 5.1. ImageTarget
El modelado esta compuesto por algunos objetos estéticos (como el respaldo del tubo, la base, el fluido), la bola (o "Sphere"), los marcadores (que inician y detienen el segundo cronómetro) y el marcador de velocidad límite. En las siguientes subsecciones analizamos los objetos más primordiales

#### 5.1.1. Sphere
El objeto Sphere contiene tres cosas primordiales: la cámara ZoomCamera (que es la que se muestra en la minipantalla), el objeto DCL (diagrama de cuerpo libre) que incluye las fuerzas y velocidades que se ilustran, y el componente script FluxController.

El objeto **DCL** contiene un componente script llamado Viscosidad_FBD que se encarga de actualizar las flechas y sus respectivos textos. 

El componente **FluxController** es quien llama a resolver el problema de fluído y el encargado de actualizar la posición de la esfera a medida que pasa el tiempo. Más adelante se desarrolla su funcionamiento con más detalle.

#### 5.1.2. Marcadores
Los marcadores (a no confundir con Marcador Límite) indican las alturas inicial y final donde se medirá el tiempo del segundo cronómetro. Es especialmente útil si se tiene que reajustar la altura respecto al tubo real, ya que el fondo puede contener varias bolas que no fueron removidas, o la altura del agua puede no ser la misma siempre. La lógica de comenzar y detener el tiempo está implementada en Sphere.cs (componente del objeto Sphere), y se llama cuando dicha esfera colisiona con cualquiera de los dos marcadores. (Nota: la detección de las colisiones es algo que Unity maneja a través de los componentes BoxCollider). 

#### 5.1.3. Marcador Límite
Este marcador indica la altura donde la bola llegó a la velocidad límite. La implementación de hacerlo aparecer y posicionarlo en la altura indicada se encuentra en FluxController.cs. El criterio para evaluar si se llegó a la velocidad terminal es que la diferencia entre la velocidad del frame actual y la del frame anterior sea menor a la constante SPEED_EPSILON.


### 5.2. Modelado numérico
En esta sección se explica cómo se resuelve el problema numérico. Todo el problema se controla y maneja desde el **FluxController**, el cual se encarga de llamar a resolver el problema y utilizar los resultados para actualizar la posición, indicar la velocidad en cada momento y saber cuándo se llega a la velocidad terminal.  
El objeto **FluxProblem** contiene todos los parámetros del problema y calcula las aceleraciones respectivas a cada fuerza. Una vez que desde FluxController se inicializa el problema (FluxProblem), el objeto **FluxProblemSolver** se encarga de resolver el problema y almacenar los resultados. Este llama a ejecutar Runge-Kutta y a integrar el resultado. Los objetos encargados de implementar estas últimas tareas son **RK4** e **Integration**. Los detalles de cómo implementan los métodos numéricos se explican en la sección [Resolución numérica](#4-resolución-numérica).