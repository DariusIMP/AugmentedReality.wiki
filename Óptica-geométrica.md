## 1. Introducción




## 2. Manual de usuario

El manual de usuario se encuentra en el siguiente [link](https://github.com/DMaitia/AugmentedReality/wiki/%C3%93ptica-geom%C3%A9trica:-manual-de-usuario)

## 3. Teoría física

La explicación de la teoría física del problema se encuentra en el siguiente [link](https://github.com/DMaitia/AugmentedReality/wiki/%C3%93ptica-geom%C3%A9trica:-teor%C3%ADa-f%C3%ADsica)

## 4. Estructura del proyecto

Debido a que cada lente tiene propiedades distintas (distancia focal y tipo de lente), es necesario hacer un aumento por cada lente. Esto implica que cada lente debe tener un _image target_ distinto, y una lógica para dibujar los trazos distinta. Para el caso, hay cuatro targets: _Converging Lens Target_, _Diverging Lens Target_, _Convex Mirror Target_ y _Concave Mirror Target_. Cada target tiene uno o dos hijos:

* **Augmentation**: Siempre presente. La principal función de este objeto es escalar, posicionar y rotar el aumento de manera tal de que encaje bien con la realidad. Contiene otro objeto que es el encargado directo del modelo 3D y su lógica

* **Canvas**: Hay casos de lentes donde la imagen que se proyecta es virtual o real dependiendo de la posición del objeto respecto al foco de la lente. Para estos casos, además del aumento se muestra también una UI para especificar dónde se ubica el objeto.

El objecto Augmentation contiene un objeto que se encarga de modelar la lógica de la lente. Dentro de dicho objeto se encuentran cuatro objetos más:

* **ObjectFigure**: Objeto 3D que modela el objeto a proyectar
* **ProjectedImage**: Objeto 3D que modela la proyección del objeto, ya sea una imagen real o virtual
* El objeto que modela la lente o espejo y la posición del foco, antifoco y centro de curvatura si existe.
* Los rayos a dibujar. En este objeto se implementa la lógica mayor de la aplicación: el cálculo de la marcha de rayos. Dada la naturaleza del problema, el cálculo de dónde un rayo intercepta la lente o espejo y hacia dónde se refracta o refleja se hace de manera matemática. Para el caso de las lentes se las considera como planas para facilitar dichos cálculos de intersección.


