## Introducción

El proyecto de Construcciones consta en poder filmar un plano de construcción ya predeterminado y, con realidad aumentada (RA) poder mostrar virtualmente los diferentes componentes de la construcción, pudiendo visualizar gráficamente cómo las cargas de las losas se distribuyen a lo largo de las vigas y las columnas.


## Manual de usuario

EL manual de usuario se encuentra en el siguiente [link](https://github.com/DMaitia/AugmentedReality/wiki/Construcciones:-manual-de-usuario)

## Estructura del proyecto

Dentro de la jerarquía de la escena de _Construcciones_ se pueden observar dos luces, ARCamera, ImageTarget, Canvas, SlidesController y EventSystem.  

**EventSystem** es un objeto propio de Unity dedicado a manejar la escena. Los detalles del mismo se especifican mejor en la [documentación de Unity](https://docs.unity3d.com/ScriptReference/EventSystems.EventSystem.html).

**ARCamera** es el objecto que contiene el componente de la cámara de la escena (notar que la cámara de la escena no es exactamente la cámara fotográfica del dispositivo). Esta cámara tiene a su vez el script _Vuforia Behaviour_ que se encarga de mostrar la cámara del dispositivo y detectar automáticamente las imágenes (Image Targets). Vale aclarar que todo esto lo maneja Vuforia, y que de parte del desarrollador no resta más que crearlo y hacer las configuraciones mínimas.  

Los objetos restantes se describen en las subsecciones siguientes

### SlidesController  

Este objeto no es más que un GameObject vacío con el script SlidesController.cs que contiene la lógica para controlar las slides. Contiene una lista de slides, las cuales se encuentran anidadas en este objeto (este detalle es exclusivamente por una cuestión de orden; los GameObjects que representen slides pueden ubicarse en cualquier lado siempre que estén referenciados desde el SlidesController). Implementa los métodos NextSlide() y PreviousSlide(). 

A su vez, el objeto ConstructionSlide tiene una colección de GameObject's a mostrar e implementa los métodos Hide() y Show() para ocultar o mostrar todos los objetos del slide. Para reproducir los audios (y los subtitulos opcionales) se utiliza el componente DialogueManager)

### ImageTarget

Los objectos ImageTarget de Vuforia son los que contienen la imagen a escanear y también los objetos virtuales a mostrar. Los componentes que estos objetos incluyen ya vienen predeterminadamente configurados por Vuforia. Sólo hay que configurar el componente 'Image Target Behaviour', especificando la base de datos de Vuforia y la textura a capturar.

Todos los objetos virtuales que se renderizarán al encontrar el plano deben ser hijos de ImageTarget, y con eso es suficiente. Los Image Targets contienen un script encargado de mostrar los objetos virtuales cuando se detecte el plano. Predeterminadamente Vuforia ofrece el script DefaultTrackableEventHandler.cs que se encarga de esto. En este proyecto se tiene un BlueprintTrackableEventHandler.cs que hereda de DefaultTrackableEventHandler y, además, muestra y esconde los botones para cambiar de slides cuando se detecta o se deja de detectar el plano, respectivamente.

### Canvas

El objeto Canvas contiene la UI de la aplicación. Esto incluye el botón FocusButton, los botones para cambiar de slides y el botón de play y pausa. El objeto **FocusButton** maneja el foco de la cámara del dispositivo para poder enfocar mejor el plano físico. Se implementó especialmente para casos donde la cámara del dispositivo no sea muy buena.  