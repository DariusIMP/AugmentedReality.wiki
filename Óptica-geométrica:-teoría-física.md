## Introducción
La óptica es la parte de la Física que estudia la luz. Denominamos luz a la pequeña porción del espectro electromagnético a la que nuestros ojos son sensibles. Nuestros ojos detectan radiaciones entre 430 y 690 nm de longitud de onda (1nm = 10^-9 m).  Según los modelos de estudio, podemos dividir la Óptica en dos grandes ramas: la Óptica Geométrica y la Óptica Física.

## Óptica geométrica

La óptica geométrica utiliza métodos para estudiar y predecir los fenómenos ópticos que se pueden describir considerando la luz como rayos emitidos por fuentes o manantiales de luz en medios isótropos (tienen las mismas propiedades físicas en todas direcciones) y homogéneos (densidad constante).  

**Rayo**: es una línea en el espacio que indica la dirección del flujo de energía luminosa emitido por una fuente. Describe la trayectoria de la luz.

## Leyes o principios fundamentales de la Óptica geométrica

Todos los fenómenos estudiados por la óptica geométrica responden a tres leyes o principios fundamentales: la propagación rectilínea de la luz, la reflexión de la luz y la refracción de la luz.  

### 1. Propagación rectilínea: "La luz se propaga en línea recta"

Para representarla, el modelo de rayo indica la dirección y sentido de su propagación.

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/linea_recta.PNG">

En general de una fuente no sale un único rayo. A un conjunto de rayos lo llamamos haz. Los haces de rayos pueden ser divergentes, paralelos o convergentes (ver dibujo).

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/haces_de_luz.PNG">

En general, cuando la luz llega a la superficie de discontinuidad de dos medios de diferente densidad óptica, parte de la luz se refleja (vuelve al mismo medio), parte se refracta (pasa al otro medio), parte se absorbe y parte se difunde. De estos fenómenos estudiaremos sólo la reflexión y la refracción de la luz. En cada caso analizaremos el fenómeno como si sólo tuviera lugar uno sólo de ellos.


### 2. Leyes de la reflexión de la luz

**1º Ley**: "El rayo incidente I, la normal N y el rayo reflejado R son coplanares"  
**2º Ley**: "El ángulo de incidencia i es igual al ángulo de reflexión r"  (i = r)

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/reflection.PNG">

Aquí tenemos que hacer mención que no todas las reflexiones cumplen con las leyes anteriores. Si estas leyes se cumplen, la reflexión que se produce la vamos a llamar reflexión especular. Hay superficies que reflejan de manera totalmente difusa (las superficies opacas) y otras que si bien tienen brillo son bastantes difusas también (ver figura).


### 3. Leyes de la refracción de la luz

Cuando un rayo incide en una superficie de discontinuidad se refracta de modo que:

**1º Ley**: "El rayo incidente _I_, la normal _N_ y el rayo refractado _R_ son coplanares"  
**2º Ley**: "El seno del ángulo de incidencia _i_ y el seno del ángulo de refracción _r_ tienen, para cada color de la luz incidente, una relación constante y positiva que se denomina índice de refracción relativo del medio al cual penetra el rayo respecto del medio del cual proviene"

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/refraccion.PNG">  

Ley de Snell:  
<img src="https://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Csin%20i%7D%7B%5Csin%20r%7D%20%3D%20%5Cfrac%7Bn_2%7D%7Bn_1%7D">


El índice de refracción de un medio respecto al vacío (índice de refracción absoluto) es adimensional `n=c/v` donde _c_ es la velocidad de propagación de la luz en el vacío y _v_ la velocidad de propagación de la luz en un medio. Luego el índice de refracción del vacío vale 1 y como la velocidad de propagación de la luz en medios transparentes es inferior a la velocidad de propagación en el vacío, los índices de refracción resultan siempre mayores a 1. Si el medio en el que se propaga es homogéneo e isótropo el índice de refracción es constante, pero, depende de la frecuencia o longitud de onda en medios dispersivos.  

Algunos valores de índices de refracción en medios isótropos y homogéneos:  
n_aire = 1,0029 ≈ 1;  
n_agua = 1,33;  
1,4 ≤ n_vidrio ≤ 1,5  


De la definición de índice de refracción absoluto surge una nueva expresión que se desprende de ella `n1 * v1 = n2 * v2 = c` y como la frecuencia de la onda en el primer medio es la misma que en el segundo medio y `λ = c * f` podemos escribir la Ley de Snell generalizada:  

<img src="https://latex.codecogs.com/gif.latex?%5Cfrac%7B%5Csin%20i%7D%7B%5Csin%20r%7D%20%3D%20n2%20%5Ccdot%20n1%20%3D%20v1%20%5Ccdot%20v2%20%3D%20%5Cfrac%7B%5Clambda_1%7D%7B%5Clambda_2%7D">

## Algunas definiciones  

* **Objeto**: es un punto que es el centro del haz de rayos incidente en un elemento óptico (espejos, dioptras, lentes, etc) en estudio.  
* **Imagen** (de un punto objeto): es el centro del haz de rayos que sale del elemento óptico en estudio (también se llama conjugado del punto objeto).  

Si por el centro del haz pasan realmente los rayos, entonces el objeto o la imagen se llaman “reales”. En cambio, si lo que pasan son las prolongaciones de los rayos, que indican la dirección del haz, la imagen o el objeto se llaman virtuales (ver figura).

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/rayos_reales_virtuales.PNG">  

## Fenómeno de reflexión: espejos  
 
Las superficies en las cuales la luz incidente se refleja más que lo que se refracta las llamaremos espejos.  

### Espejos planos: formación de imágenes

Llamaremos traza del espejo a la intersección del espejo con la superficie de la hoja.

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/espejo_plano.PNG">  

_A_ es el centro del haz incidente, por lo tanto es el objeto. Como _A_ emite radiación es un objeto real. 
_A’_ es el conjugado de _A_. Es el punto, centro del haz que sale del espejo. Decimos que _A’_ es la imagen de _A_. Pero como por _A’_ no pasan los rayos sino sus prolongaciones, entonces es una imagen virtual. Nótese que un espejo plano proporciona para todo objeto real una imagen que es siempre virtual, porque el haz reflejado en el espejo plano es divergente.


### Reflexión de espejos esféricos

Convenciones que utilizaremos para que las imágenes no tengan deformaciones, es que haya una relación de biunicidad (a un punto imagen le corresponde uno y sólo un punto objeto y viceversa).

**Aproximación paraxial**: todo ángulo <img src="https://latex.codecogs.com/gif.latex?%5Ctheta"> involucrado en la descripción de la formación de imágenes debe cumplir que <img src="https://latex.codecogs.com/gif.latex?%5Ctan%20%5Ctheta%20%5Capprox%20%5Csin%20%5Ctheta%20%5Capprox%20%5Ctheta">

El espejo esférico será entonces un casquete de dimensiones muy pequeñas con respecto a la totalidad de la esfera de la que forma parte. Sus dimensiones serán mucho más pequeñas que su radio de curvatura. Su concavidad o convexidad casi no se verán en la realidad. Sin embargo, en los gráficos lo haremos más evidente para poder distinguir un espejo cóncavo de uno convexo.

**Convención utilizada**: sentido positivo contrario a la luz incidente.


### Fórmula de los espejos esféricos

Dado un espejo cóncavo denominaremos eje principal a la recta que contiene el centro de curvatura _C_ y al vértice _V_ del mismo. Para encontrar la imagen de un punto _P_ ubicado en el eje principal vamos a utilizar el punto _V_ como centro de referencia y un sistema de coordenadas cartesianas ortogonales _xy_, de modo que _x_ tenga sentido contrario al de la luz incidente (convención). Para encontrar la imagen usaremos dos rayos que cumplan con las leyes de la reflexión especular. Uno en la dirección del eje _x_ y otro de una dirección cualquiera. ¿Es suficiente con dos? ¿por qué?

El rayo que incide en el espejo en dirección del eje principal se refleja sobre sí mismo ya que incide formando un ángulo de 0º. El segundo lo hace de modo que el ángulo _i_ sea igual al ángulo _r_.  El punto _P’_ es la imagen de _P_ y su posición es _x’_ (notemos que todo objeto que se encuentre sobre el eje principal del espejo tendrá su imagen sobre el mismo eje).

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/concavo_1.PNG">  

**Fórmula de Descartes para espejos esféricos:**  

<img src="https://latex.codecogs.com/gif.latex?%5Cfrac%7B1%7D%7Bx%7D%20&plus;%20%5Cfrac%7B1%7D%7Bx%27%7D%20%3D%20%5Cfrac%7B2%7D%7BR%7D">

**x**: es la posición (abscisa) del objeto sobre el eje principal  
**x’**: es la posición de la imagen sobre el eje principal.  
**R**: es la posición del centro de curvatura C  


### Focos

Llamamos _F_ foco principal objeto al punto del eje principal que tiene su imagen en el infinito. Distancia focal objeto _f_ es la posición (abscisa) del foco principal objeto respecto al vértice del espejo.  

Llamamos _F’_ foco principal imagen al punto del eje principal imagen de un objeto en el infinito. Distancia focal imagen _f’_ es la posición (abscisa) del foco principal imagen respecto al vértice del espejo.

Distancia focal objeto:  

<img src="https://latex.codecogs.com/gif.latex?x%27%20%5Crightarrow%20%5Cinfty%20%5CRightarrow%20x%27%20%3D%20f%27%20%5CRightarrow%20f%27%20%3D%20%5Cfrac%7BR%7D%7B2%7D">

Distancia focal imagen:  

<img src="https://latex.codecogs.com/gif.latex?x%20%5Crightarrow%20%5Cinfty%20%5CRightarrow%20x%20%3D%20f%27%20%5CRightarrow%20f%20%3D%20%5Cfrac%7BR%7D%7B2%7D">

**Vemos que ambos focos coinciden en un punto cuya posición (distancia focal) está a R/2 del vértice.**  

Para encontrar la imagen de un objeto utilizaremos entonces tres rayos principales (siempre paraxiales). El rayo proveniente del infinito (paralelo al eje principal) cuyo rayo reflejado (imagen) debe pasar por el foco principal, el rayo que pasa por el centro de curvatura que se refleja sobre sí mismo y el tercero por reversibilidad del camino óptico es el que incide por el foco que se refleja paralelo al eje principal.

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/concavo_2.PNG">  

### Agrandamiento lateral

Se denomina aumento lateral o agrandamiento lateral a la razón del tamaño de la imagen (_y’_) respecto del tamaño del objeto (_y_). Esta razón se calcula con el valor y signo de las ordenadas, y permite conocer si la imagen es mayor, igual o menor y al mismo tiempo si es derecha o invertida respecto del objeto.

<img src="https://latex.codecogs.com/gif.latex?A%20%3D%20%5Cfrac%7By%27%7D%7By%7D">

Como nos interesa conocer estos datos para diferentes objetos, vamos a encontrar una expresión independiente de las ordenadas.

<img src="https://latex.codecogs.com/gif.latex?A%20%3D%20%5Cfrac%7By%27%7D%7By%7D%20%3D%20%5Cfrac%7B-x%27%7D%7Bx%7D">

Observemos que estas fórmulas son aplicables a espejos planos imponiendo como condición que _R_ tienda a infinito, con lo que resulta:

<img src="https://latex.codecogs.com/gif.latex?x%27%20%3D%20-x">

<img src="https://latex.codecogs.com/gif.latex?A%20%3D%201">


### Formación de imágenes en espejos esféricos  

#### Espejos cóncavos

Usaremos como objetos flechas perpendiculares al eje principal y con origen en el mismo ubicados de modo que `x1 > xC`, `x2 = xC`, `xC > x3 > f`, `x4 =f`

`f > x5 > 0`  y  `x6 < 0` (objeto virtual). Para resumir todo en una sola figura tomamos sólo dos rayos para encontrar las imágenes. El paralelo al eje principal que se refleja pasando por el foco y el que pasa por el centro de curvatura que se refleja sobre sí mismo.  
Observemos que la imagen del objeto colocado en el foco (4) está en el infinito. Además, la imagen del objeto virtual (6) es real.

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/concavo_3.PNG">  

#### Espejos convexos

En este caso el radio de curvatura y la distancia focal son negativos porque el foco F y el centro de curvatura C son virtuales (están detrás del espejo).

Tendremos nuevamente 6 casos, pero, sólo un caso de objeto real (x>0) y 5 casos de objeto virtual. Utilizaremos el mismo par de rayos utilizados en el espejo cóncavo, de modo de poder dibujar todos los casos en un solo gráfico.

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/convexo.PNG">  

**Conclusión**: la imagen en un espejo cóncavo es generalmente real y en un convexo es generalmente virtual. La excepción se produce cuando el objeto está entre el foco y el espejo.  

## Fenómeno de refracción

### Lentes delgadas

Denominamos lente delgada a toda lente cuyo espesor es despreciable frente a las otras dimensiones de la lente. 

Fórmula de Descartes para Lentes Delgadas: 

<img src="https://latex.codecogs.com/gif.latex?%5Cfrac%7B1%7D%7Bx%7D%20-%20%5Cfrac%7B1%7D%7Bx%27%7D%20%3D%20%5Cfrac%7B1%7D%7Bf%7D%20%3D%20-%20%5Cfrac%7B1%7D%7Bf%27%7D">

Fórmula del constructor de las lentes delgadas:          

<img src="https://latex.codecogs.com/gif.latex?%5Cfrac%7B1%7D%7Bf%7D%20%3D%20%5Cleft%20%28%20%5Cfrac%7Bn_y%7D%7Bn_medio%7D%20-%201%20%5Cright%20%29%20%5Ccdot%20%5Cleft%20%28%20%5Cfrac%7B1%7D%7BR_2%7D%20-%20%5Cfrac%7B1%7D%7BR_1%7D%20%5Cright%20%29%20%3D%20-%20%5Cfrac%7B1%7D%7Bf%27%7D">

Los focos principales equidistan de la lente y están a uno y otro lado de la misma.

Aumento Lateral de las lentes delgadas:

<img src="https://latex.codecogs.com/gif.latex?A_T%20%3D%20%5Cfrac%7Bx%27%7D%7Bx%7D">

Las lentes delgadas las podemos dividir en convergentes y divergentes. (ver figura)

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/lentes.PNG">  

Las tres primeras son convergentes: biconvexa, plano convexa y menisco cóncavo-convexo

Las otras tres son divergentes: bicóncava, plano cóncavo y menisco cóncavo-convexo.

Las lentes delgadas tienen espesor despreciable y por esta razón no conviene representarlas con la curvatura de sus dioptras.  

Si observamos vemos que las convergentes tienen el centro más grueso que los bordes, en cambio, las divergentes tienen el centro más delgado que los bordes. Es por esta razón que simbolizaremos a las lentes delgadas convergentes como una flecha doble que indica que el centro es más grueso que los bordes y la divergente con extremos que se abren. 

La diferencia entre ambas es que, en la lente divergente, la distancia focal objeto es positiva (está del lado de la luz incidente).  Nos falta indicar que el punto de intersección de la lente con el eje óptico, punto en el que coinciden también los vértices de las dioptras, se denomina centro óptico de la lente y tiene la característica que todos los rayos paraxiales que pasan por él no se desvían. Es como si la lente no estuviera. 

### Formación de imágenes en lentes

#### Lentes Convergentes

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/imagen_convergente.PNG">  

#### Lentes divergentes

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Optica/imagen_divergente.PNG">  




