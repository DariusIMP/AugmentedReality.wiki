# Caso de uso: Peralte y plano inclinado

## Objetivo
El objetivo de esta aplicación es poder ilustrar de una forma más visual el caso del del peralte y los aspectos principales a considerar desde un punto de vista físico en la asignatura Física 1.

Se toma como punto de partida el hecho de que hay distinto aspectos considerar en el planteo de este problema y situaciones que deben ser analizadas como casos independientes, para lo cual el poder ver una experiencia en tiempo real modificando los elementos que hacen a cada caso de estudio en cuestión, permite simplificar la visualización del fenómeno e incorporar más rápidamente los conceptos.

## Elementos principales
Para esta práctica se utiliza principalmente un plano inclinado diseñado para poder ser fácilmente detectado por el sistema de realidad aumentada, dado que el plano inclinado es el eje de la experiencia en donde se van sucediendo los diferentes casos a estudiar.

## Aplicación
La aplicación, pensada para correr en un celular inteligente o tablet, hace principalmente uso de la cámara del dispositivo en cuestión para poder detectar la escena y sobre la misma mostrar los elementos aumentados.

En este caso el elemento central es un plano inclinado con inclinación variable, y sobre el mismo se aumentan objetos tales como un automóvil que describe una trayectoria sobre la pista mientras que en tiempo real pueden observarse diferentes magnitudes que hacen al entendimiento del proceso dinámico que ocurre en la experiencia.

Mediante una serie de menúes pueden ajustarse parámetros relativos al rozamiento y velocidad del vehículo entre otros.

## Uso de la aplicación y ejemplos de cada caso

### Funcionamiento general
Al ingresar a la aplicación se puede elegir entre una serie de experiencias para distintas asignaturas. En este caso vamos a trabajar con la de “peralte” como ejercicio de dinámica aplicado a física 1 (física mecánica).

Seguido de elegir la experiencia, aparecerá en pantalla la figura superpuesta a la imagen de la cámara de un plano inclinado con la misma apariencia y textura que el plano inclinado real sobre el que se producirá el aumento.

<p align="center">
  <img width="400"
   src="https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/plano_inclinado.jpg">
</p>
<p align="center">
  Figura 1: Modelo de plano inclinado
</p>


En este punto se debe alinear la tablet o celular con el plano inclinado real y también ajustar el ángulo y tamaño para que la figura superpuesta coincida lo mejor posible con el plano real.


<p align="center">
  <img width="400"
   src="https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/aumento_inicial.jpg">
</p>
<p align="center">
 Figura 2: Aumento inicial realizado
</p>


Como se ve en la figura sobre el plano inclinado real aparece una pista con peralte por la que se desplaza un auto de manera continua.


### Modo de Uso

Es importante mencionar que en cualquiera de los modos de uso, para una mejor experiencia se recomienda fijar en una posición fija de modo de evitar que la aplicación pueda perder el seguimiento del plano inclinado y la experiencia se cierre.

Otro aspecto a notar es que dependiendo la posición que adoptemos con el dispositivo apuntando al plano inclinado, la perspectiva de toda la escena incluido el aumento, puede variar, permitiendo apreciar mejor diferentes elementos dependiendo de cómo sea ajustado.

A partir de acá puede elegirse entre dos modalidades de funcionamiento:

* Modo demostrativo: En este caso toda la experiencia avanza sola pasando por lo distintos elementos que la misma intenta ilustrar mediante los diferentes casos que pueden darse para el caso del móvil en la pista. Esto es, diagramas de cuerpo libre con su fuerzas con dirección y módulo graficado por los casos límite. Todo esto mientras la aplicación es relatada por una “voz en off”. Para ingresar en este modo solo hay que presionar el botón de “Play” (triángulo apuntando a la derecha) que figura al pie y en el centro de la pantalla.

* Modo interactivo: Este modo consiste poder explorar de manera directa y vía los diferentes menúes que incluye la aplicación, las diferentes variantes que presenta la experiencia, pudiendo interactuar con las mismas.

<p align="center">
  <img width="400"
   src="https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/menues_1.jpg">
</p>
<p align="center">
 Figura 3: Despliegue de diferentes menúes 1
</p>

<p align="center">
  <img width="400"
   src="https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/menues_2.jpg">
</p>
<p align="center">
 Figura 4: Despliegue de diferentes menúes 2
</p>

#### Modo interactivo
En este modo hay una serie de menúes de los cuales el usuario puede valerse para ir desplegando la distintas funciones y opciones disponibles en la experiencia. A continuación se listan dichas funciones y opciones.

##### Fuerzas reales:
Desde el menú que está representado como un “copo de nieve” se puede ingresar a distintos modos de ver las fuerzas actuantes. En el submenú “Fuerzas reales” se pueden apreciar las fuerzas reales actuantes sobre el cuerpo.

##### Fuerzas en XY:
Desde mismo menú descrito en el ítem anterior pero accediendo al submenú “fuerzas en XY” se puede ver cómo se despliega la descomposición de las fuerzas en las coordenadas cartesianas.

##### Velocidad límite máxima:
En este modo se despliega sobre el vehículo un diagrama de cuerpo libre que corresponde al caso límite de la velocidad máxima que puede alcanzar el vehículo antes de salirse de la pista. De este modo se ilustra cómo además de los vectores Peso y Normal, aparece una fuerza de rozamiento en la dirección hacia el centro del radio de curvatura, compensando el movimiento del vehículo en su trayectoria.

##### Velocidad límite mínima:
Contrariamente al caso anterior, en este modo se despliega sobre el vehículo un diagrama de cuerpo libre que corresponde al caso límite de la velocidad mínima que puede alcanzar el vehículo antes de caer hacia el centro de la pista. Se ilustra cómo además de los vectores Peso y Normal, aparece una fuerza de rozamiento en la dirección hacia afuera de la pista compensando el movimiento del vehículo en su trayectoria para mantenerlo sobre la pista.

<p align="center">
  <img width="400"
   src="https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/DCL.jpg">
</p>
<p align="center">
 Figura 5: Vehículo con diagrama de cuerpo libre
</p>


##### Parámetros generales:

Los parámetros principales que pueden ajustarse en el primer menú arriba de todo a la izquierda, corresponden a la velocidad del auto, así como la opacidad de la pista mostrada, entre otros.

