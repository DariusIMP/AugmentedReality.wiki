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

<IMAGE 1>

Imagen 1: Instalación de Unity con compatibilidad con Vuforia

Luego de instalar el framework hay que proceder a crear un proyecto nuevo para empezar a trabajar. Se puede seguir estos pasos aquí.
Setup en windows corriendo en entorno Linux
Para el caso en el que se tenga que instalar el framework en un entorno Linux, se puede utilizar una máquina virtual por ejemplo virtualBox y allí dentro instalar un Windows que cumpla con los requerimientos. En principio tiene que ser un Windows de 64-bits. Las pruebas en el proceso del desarrollo de este proyecto se hicieron con un Windows 10.

Trabajando con Unity + Vuforia
Creando un proyecto en Unity con Vuforia
Se ingresa a la aplicación

- Se crear un proyecto nuevo dejando tildado que sea con objetos 3D

- Una vez que cargan todos los componentes del proyecto, se debe ir a: GameObject → Vuforia Engine → AR Camera, como puede verse en la figura:


<IMAGE 2>

Esto lo que hace es agregar el objeto “cámara” (parte de Vuforia) que se utilizará para reconocer targets en la escena.

- Luego, con el objeto Antes de poder usar Vuforia dentro de Unity hay que activar la compatibilidad, para la cual hay que ir a Edit → Project Settings → Player y en “XR Settings” asegurarse que “Vuforia Augmented Reality Supported” esté tildado.

- Luego hay que volver a https://developer.vuforia.com/vui/develop/licenses hacer click en la licencia que habíamos generado inicialmente y copiarla, porque la misma se debe introducir en el proyecto para utilizar recursos de Vuforia en Unity. Ver la siguiente imagen.

- Finalmente, teniendo seleccionado “AR Camera”, ir abajo en el menú de la columna derecha, clickear en Vuforia Configurations y luego pegar la key licence en el cuadro de diálogo que figura en la imagen 3.

<IMAGE 3>





