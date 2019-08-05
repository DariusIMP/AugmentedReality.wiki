# Herramientas utilizadas y configuración

## Vuforia
Vuforia es un SDK (software Development Kit) para el desarrollo de aplicaciones de realidad aumentada en dispositivos móviles. Es una herramientas la cual es parte de una suite de productos mucho más grande, y a su vez está particionada a varias sub-herramientas y distintos kits para el desarrollo de productos específicos. Algunas de estas sub-herramientas o sub-kits son pagos, sin embargo la library se puede usar libremente.
Su característica principal es el uso de técnicas de visión por computadora para resolver todo lo referente al seguimiento (tracking) de imágenes (lo que en el SDK se conoce como ImageTarget) y seguimiento de modelos 3D, lo que se conoce como ModelTarget.

### Comenzar con Vuforia

#### Registrarse
Lo primero que hay que hacer para poder trabajar con este SDK es registrarse creando una cuenta en: https://developer.vuforia.com/vui/auth/register

#### Loguearse o iniciar sesión
 - Luego de tener una cuenta siempre habrá que iniciar sesión en: 
https://developer.vuforia.com/vui/auth/login (este proceso hay que hacerlo cada vez que se quiera trabajar con el SDK).

- Una vez habiendo iniciado sesión hay que crear un license key ingresando en Develop

- Luego para poder trabajar con los elementos que maneja el SDK hay que crear una base de datos en la sección Target Manager → “_Add database_”, en este caso vamos a elegir la del tipo “_device_”.

## Elementos principales y su uso

#### Image target
Este componente tiene la capacidad de generar modelos 3D que se se pueden integrar en una escena de realidad aumentada, a partir de reconocer una imagen o un patrón 2D. De esta forma ubicando ciertos patrones o imágenes en la escena que luego se “apunta” con la cámara, se puede lograr que “cobren vida” objetos 3D que virtuales que aparecen en la escena real. Por ejemplo se podría hacer aparecer un vehículo virtual sobre una pista real, a partir de un patrón apoyado dicha pista.

#### Model target
Complementariamente al componente Image target, este componente permite identificar un objeto del mundo real con una determinada forma y/o característica, y a partir del mismo crear un entorno virtual que aparece en la escena real. Por ejemplo se podría crear un escenario virtual de un mundo de fantasía al detectar en la cámara un muñeco que sea el personaje de una película.

#### Target manager
Es el espacio dentro de Vuforia donde están almacenadas las bases de datos que van a contener los distintos targets que vayas agregando para luego poder utilizar en cada proyecto.

## Unity
Unity es un framework o entorno de desarrollo cross plataforma que permite el desarrollo del aplicación que usan un motor gráfico 3D. Particularmente tiene la capacidad de estar bien integrado con el SDK Vuforia, lo cual agiliza el desarrollo de aplicaciones para Realidad Aumentada (RA). Esta herramienta solo funciona en sistemas Windows o MAC-OS. Para hacerlo correr en un entorno Linux se requiere el uso de algún sistema de virtualización.

Unity trabaja con el concepto de “Escenas”. Dentro de las escenas, se agregan y ubican los diferentes tipos de elementos u objetos con los que trabaja Unity. Estos objetos se conocen como “GameObjects”. Los GameObjects pueden ser objetos que son parte de lo que observaremos en la escena, se le hará seguimiento, etc, o bien herramientas u otros elementos de soporte como cámaras u objetos que agregan comportamientos.

### Comenzar en Unity
- Para poder trabajar con proyectos en la nube, compartidos es necesario crearse un usuario en Unity, aunque no se necesita para empezar a trabajar localmente. Para eso hay que ingresar aquí

- Primero hay que descargar el framework correspondiente a la versión de sistema operativo que tengamos. Hay varias versiones pagar por lo cual hay que descargar desde donde dice que es para uso personal que aplica a un caso académico también. En este punto hay que estar seguro que se agrega la compatibilidad con Android y también la integración con Vuforia, tildando los correspondientes checkboxes, como se puede ver en la siguiente imagen: 

![](https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/unity-installation.png)

Imagen 1: Instalación de Unity con compatibilidad con Vuforia

Luego de instalar el framework hay que proceder a crear un proyecto nuevo para empezar a trabajar. Se puede seguir estos pasos aquí.
Setup en windows corriendo en entorno Linux
Para el caso en el que se tenga que instalar el framework en un entorno Linux, se puede utilizar una máquina virtual por ejemplo virtualBox y allí dentro instalar un Windows que cumpla con los requerimientos. En principio tiene que ser un Windows de 64-bits. Las pruebas en el proceso del desarrollo de este proyecto se hicieron con un Windows 10.

Trabajando con Unity + Vuforia
Creando un proyecto en Unity con Vuforia
Se ingresa a la aplicación

- Se crear un proyecto nuevo dejando tildado que sea con objetos 3D

- Una vez que cargan todos los componentes del proyecto, se debe ir a: GameObject → Vuforia Engine → AR Camera, como puede verse en la figura:

![](https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/creacion%20de%20proyecto.png)

Esto lo que hace es agregar el objeto “cámara” (parte de Vuforia) que se utilizará para reconocer targets en la escena.

- Luego, con el objeto Antes de poder usar Vuforia dentro de Unity hay que activar la compatibilidad, para la cual hay que ir a Edit → Project Settings → Player y en “XR Settings” asegurarse que “Vuforia Augmented Reality Supported” esté tildado.

- Luego hay que volver a https://developer.vuforia.com/vui/develop/licenses hacer click en la licencia que habíamos generado inicialmente y copiarla, porque la misma se debe introducir en el proyecto para utilizar recursos de Vuforia en Unity. Ver la siguiente imagen.

- Finalmente, teniendo seleccionado “AR Camera”, ir abajo en el menú de la columna derecha, clickear en Vuforia Configurations y luego pegar la key licence en el cuadro de diálogo que figura en la imagen 3.

![](https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/add%20licence%20key.png)

### Añadir targets en la escena
- Para agregar un ImageTarget ir a: GameObject → Vuforia Engine → Image. Esto crea una objeto que va a contener a nuestra imagen que funcione como “Image Target”.

- A continuación queremos poder agregar una imagen para poder hacer el seguimiento. Para eso volvemos a la base de datos que creamos en Vuforia, luego “Target Manager” → Click en la base de datos que hayamos creado y luego “Add Target”. Para agregar el target además de elegir la imagen que queramos, hay que darle el tamaño en “unidades de la escena”, cada unidad de la escena es 1m. Así que tenemos que poner la escala que corresponda dependiendo del tamaño de nuestra imagen.

- Luego de hacer este paso el sistema pregunta si se quiere importar una base de objetos default. Esto puede servir para tener objetos de prueba.
Ir a Vuforia, agregar un elemento a la base de datos, descargarlo, importarlo desde el proyecto y elegir, parados sobre el elemento, que el database sea el nuestro y no el default (ver imagen):

![](https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/image_target.png)

- Para importarlo si no se abre automáticamente el cuadro de diálogo, ir al lugar donde se descargó y hacerle doble click.

- Luego en Assets → resources arrastrando y soltando desde cualquier carpeta, agregar la imagen objetivo que queremos que aparezca al seguir nuestro ImageTarget.

- A continuación en la zona del panel de “project” justo debajo de la escena, parados en Assets → resources hacer click derecho → create → material y ponerle un nombre que puede coincidir con el de la imagen objetivo.

- Parados sobre el nuevo “material” creado hacer click y sin soltar arrastrar la imagen objetivo hasta el tilde de la zona de configuración del material, llamado “Albedo” (ver imagen):

![](https://github.com/DMaitia/AugmentedReality/blob/master/Documentation/Images/material.png)

- Luego click derecho sobre el elemento ImageTarget y crear un elemento “quad” que será el contendor para el “material”.

- Arrastrar el “material” creado al elemento “quad” del ImageTarget.

Luego de haber seguido estos pasos, se le puede dar play a la escena, escena y al mostrar frente a la webcam el elemento impreso coincidente con el objeto que se cargó de la base de datos de Vuforia, se podrá apreciar que aparece en pantalla y se le hace seguimiento al mover el patrón frente a la webcam, del elemento cargado como “imagen objetivo”.

## Unity
- https://docs.unity3d.com/Manual/vuforia_get_started_project_setup.html
- https://unity3d.com/partners/vuforia

## Vuforia
- https://library.vuforia.com/getting-started/overview.html
- https://library.vuforia.com/articles/Training/getting-started-with-vuforia-in-unity.html
- https://library.vuforia.com/articles/Solution/How-To-Work-with-Device-Databases
- https://engine.vuforia.com/features.html
- https://developer.vuforia.com/vui/develop/databases

## Tips y error handlings
- Para poder trabajar más ágilmente se puede configurar el proyecto para mostrar directamente el aumento sin necesidad de enfocar el Image o Model Target. Para esto, desactivar las componentes _Image/Model Target Behaviour_ y _Default Trackable Event Handler_

