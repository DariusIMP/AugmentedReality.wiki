Una vez abierta la aplicación el usuario debe apuntar con su cámara al código QR que permite comenzar el aumento. Dicho código puede encontrarse [aquí](https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Viscosidad/qr-viscosidad_scaled.jpg). Una vez reconocido aparecerá el aumento como se ilustra en la siguiente captura

<br/>

<img src="https://raw.githubusercontent.com/DMaitia/AugmentedReality/master/Documentation/Images/Viscosidad/augment.jpg" alt=“drawing” width=450>

<br/><br/>

De la interfaz gráfica se pueden observar cuatro elementos importantes. El primero son los cronómetros. El **tiempo real** es el tiempo en que la bola tarda en llegar al fondo desde que comenzó a caer. El **tiempo virtual** es el tiempo en el que la bola atraviesa el primer marcador y llega al segundo.  

Abajo a la derecha se encuentra el botón de **Soltar**. Este botón suelta la bola para dejar que caiga y que comience el cronómetro de tiempo real. Una vez presionado, el botón cambia de texto a **Disponer** para terminar la caída y colocar la bola de nuevo en la posición inicial. La aplicación en este estado queda a la espera de que el usuario vuelva a soltar la bola.

Arriba a la derecha se puede observar una cámara en zoom que sigue a la bola cayendo. Además, se observan las diferentes fuerzas que actúan en la bola y sus magnitudes, junto con la velocidad del momento. Notar que dichas fuerzas sólo se ilustran en esta cámara.

<br/>

<img src="https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/Viscosidad/limit.jpg" width=450>

<br/><br/>

El último elemento es el botón de configuraciones, donde se pueden modificar la altura de los marcadores.

<br/>

<img src="https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/Viscosidad/params.jpg" width=450>

<br/><br/>

Cuando la velocidad de la bola llega a la velocidad terminal se muestra una etiqueta indicando cuál es dicha velocidad y la altura en donde se detectó. Vale aclarar que la detección de la velocidad terminal no se hace de forma matemática sino que se detecta discretamente si el cambio entre cuadro y cuadro es menor a un valor suficientemente pequeño.

