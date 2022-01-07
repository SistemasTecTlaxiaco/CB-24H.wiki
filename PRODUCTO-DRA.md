# **CONTENIDO**

Tabla de ilustración

INTRODUCCIÓN

INTEGRANTES DEL PROYECTO

ALCANSE DE LA ARQUITECTURA

OBJETIVOS DE LA ARQUITECTURA

INTERFAZ GRAFICA DE LA APLICACIÓN

Prototipo (Mockups) en ADOBE XD

Actualización de la aplicación

DIAGRAMA DE CLASES

DIAGRAMA DE SECUENCIA 

Vista de Datos (Diagrama Relacional)

DIAGRAMA DE COMPONENTES 

DIAGRAMA DE ESTADOS

DIAGRAMA DE DESPLIEGUE 

MODELO VISTA CONTROLADOR

Aplicación de la metodología SCRUM para el desarrollo

Beneficios 

Sprint #1

Front-End

Back-End 

Sprint #2

Front-End

Back-End 

Diseño de la aplicación final.

Codificación de Front-End

Codificación Back-End

Resultado final 

Conclusión

REFERENCIA

# **TABLA DE ILUSTRACION**

ILUSTRACIÓN 1 VISTA PRINCIPAL DE LA APLICACIÓN

ILUSTRACIÓN 2 LOGEO
ILUSTRACIÓN 3 REGISTRO DE LOCAL

ILUSTRACIÓN 4 REGISTRO DE USUARIO

ILUSTRACIÓN 5 VISTA DEL LOCAL

ILUSTRACIÓN 6 HORARIOS DE SERVICIO

ILUSTRACIÓN 7 VISTA FINAL

ILUSTRACIÓN 8 ACTUALIZACIÓN DE LOGIN

ILUSTRACIÓN 9 ACTUALIZACIÓN DE REGISTRO

ILUSTRACIÓN 10 CREAMOS LA VISTA HOME

ILUSTRACIÓN 11 CREAMOS LA VISTA HISTORIAL

ILUSTRACIÓN 12 CREAMOS LA VISTA MAPA

ILUSTRACIÓN 13 CREAMOS LA OPCIÓN DE PERSONALIZAR USUARIO

ILUSTRACIÓN 14 CREAMOS OPCIÓN DE CONTRASEÑA

ILUSTRACIÓN 15 DIAGRAMA DE CLASES

ILUSTRACIÓN 16 DIAGRAMA DE SECUENCIA

ILUSTRACIÓN 17 VISTA DE DATOS

ILUSTRACIÓN 18 DIAGRAMA DE COMPONENTES

ILUSTRACIÓN 19 DIAGRAMA DE ESTADO

ILUSTRACIÓN 20 DIAGRAMA DE DESPLIEGUE 

ILUSTRACIÓN 21 MVC

ILUSTRACIÓN 22 EN PROCESO (1-2-3) DE DESARROLLO

ILUSTRACIÓN 23 EN PROCESO (4-5-6) DE DESARROLLO

ILUSTRACIÓN 24 EN PROCESO (7-8-9) DE DESARROLLO

ILUSTRACIÓN 25 EN PROCESO (1-2-3-4) DE DESARROLLO

ILUSTRACIÓN 26 EN PROCESO (3-4-5) DE DESARROLLO

ILUSTRACIÓN 27 CARPETAS DE MVC

ILUSTRACIÓN 28 ARCHIVO CONTROLLER.PHP

ILUSTRACIÓN 29 ARCHIVO MODELO.PHP

ILUSTRACIÓN 30 ARCHIVO DE VISTA.PHP

ILUSTRACIÓN 31 ABRIMOS APLICACION Y HACEMOS LOGEO

ILUSTRACIÓN 32 LOGEO USUARIO

ILUSTRACIÓN 33 REGISTRO DE NUEVO LOCAL

ILUSTRACIÓN 34 USUARIO Y NEGOCIO INSERTADOS

ILUSTRACIÓN 35 LOGEO DE USUARIO

ILUSTRACIÓN 36 BASE DE DATOS EN LINEA

ILUSTRACIÓN 37 RETOMAMOS EL DESARROLLO (1-2-3)

ILUSTRACIÓN 38 RETOMAMOS EL DESARROLLO (4-5-6)

ILUSTRACIÓN 39 RETOMAMOS EL DESARROLLO (7-8-9)

ILUSTRACIÓN 40 RETOMAMOS EL DESARROLLO (1-2-3-4) 

ILUSTRACIÓN 41 RETOMAMOS EL DESARROLLO DE (3-4-5)

ILUSTRACIÓN 42 INICIO DE LA APLICACIÓN

ILUSTRACIÓN 43 LOGIN

ILUSTRACIÓN 44 VISTA DE REGISTRO

ILUSTRACIÓN 45 VISTA HOME 

ILUSTRACIÓN 46 SECCIÓN DE HISTORIAL

ILUSTRACIÓN 47 MAPA DE LA APLICACIÓN

ILUSTRACIÓN 48 USUARIO Y CONTRASEÑA 

ILUSTRACIÓN 49 ACTUALIZAR CONTRASEÑA

ILUSTRACIÓN 50 PÁGINA PRINCIPAL

ILUSTRACIÓN 51 PÁGINA DE LOGIN

ILUSTRACIÓN 52 PAGINA DE REGISTRO

ILUSTRACIÓN 53 CONTROLADOR PRINCIPAL PARA LA VISTA HOME

ILUSTRACIÓN 54 CONEXIÓN A LA BASE DE DATOS

ILUSTRACIÓN 55 CONTROLADOR DE HISTORIAL

ILUSTRACIÓN 56 ARCHIVO DE AUTENTIFICACIÓN DE USUARIOS

ILUSTRACIÓN 57 ARCHIVO JS

ILUSTRACIÓN 58 ARCHIVOS PARA BUGS

ILUSTRACIÓN 59 VISTA HOME. 

ILUSTRACIÓN 60 SECCIÓN DE HISTORIAL

ILUSTRACIÓN 61 SECCIÓN MAPA

ILUSTRACIÓN 62 NOMBRE Y FOTO CARGADOS EXITOSAMENTE

ILUSTRACIÓN 63 PANEL DE ACTUALIZAR LA CONTRASEÑA




## INTRODUCCIÓN 
Mediante este documentos se pretende realizar un informe sobre todos los puntos generales con las cuales se aplicaran en la aplicación y la forma en la que estará estructurara o bien la arquitectura de la aplicación como el prototipo, diseño (mockups) y la actualización de este mismo, la  base de datos ya no se le realizara ninguna modificación ya que la estructura ya está definida, codificación, etc. De igual manera vamos a comprender la estructura del MODELO VISTA CONTROLADOR o bien MVC con la cual vamos a trabajar para estructurar nuestra aplicación y de igual manera conocer que es MVC y para que nos sirve este modelo.`
`También se documentara la codificación del Front-End y el Back-End  del desarrollo de la aplicación que será desarrollado mediante arquitectura MVC y realizar pruebas para que la aplicación sea funcional. 

| **Integrantes** | **Rol**
|------------|-----|
|**`Samuel José Antonio`** |[[Lider de Proyecto]] :man_artist: 🧥  
|**`María Concepción García Castro`**  |[[Tester]] :mag: :shipit:        
|**`Ana Laura Aparicio Hernández`**		|[[Diseñadora]] :1234: :art:                        
|**`Elvis Cruz Bautista`** |[[Programador y Analista]] :computer: :man_technologist: 

# ALCANSE DE LA ARQUITECTURA.
La arquitectura de software tiene un rol muy importante en el desarrollo de software ya que mediante este nos basaremos para un buen desarrollo de la aplicación aplicando las funcionalidades correctamente como puede ser requisitos funcionales o no funcionales para mostrar una buena calidad de software al usuario y que el sistema sea seguro, confiable y que tenga un buen rendimiento.
El sistema que pretendemos realizar será una aplicación hibrida ya que deseamos que se pueda acceder desde una plataforma web, como de igual manara desde un dispositivo móvil. Pero por el momento solo se desarrollara en la plataforma web. Para poder utilizar la aplicación web y tener acceso a nuestra plataforma solo los que deseen registrar o agregar algún local con el que cuenten solo serán los que podrán crear un registro en el cual pondrán los datos del usuario, nombre del local y la ubicación para que este puede visualizarse en el mapa con el que contaremos. Recalcando el software será de aplicación web, por lo que se ejecutara mediante una computadora accediendo desde nuestra página web.
ALCANSE DE LA ARQUITECTURA.
La arquitectura de software tiene un rol muy importante en el desarrollo de software ya que mediante este nos basaremos para un buen desarrollo de la aplicación aplicando las funcionalidades correctamente como puede ser requisitos funcionales o no funcionales para mostrar una buena calidad de software al usuario y que el sistema sea seguro, confiable y que tenga un buen rendimiento.
El sistema que pretendemos realizar será una aplicación hibrida ya que deseamos que se pueda acceder desde una plataforma web, como de igual manara desde un dispositivo móvil. Pero por el momento solo se desarrollara en la plataforma web. Para poder utilizar la aplicación web y tener acceso a nuestra plataforma solo los que deseen registrar o agregar algún local con el que cuenten solo serán los que podrán crear un registro en el cual pondrán los datos del usuario, nombre del local y la ubicación para que este puede visualizarse en el mapa con el que contaremos. Recalcando el software será de aplicación web, por lo que se ejecutara mediante una computadora accediendo desde nuestra página web.

# OBJETIVOS DE LA ARQUITECTURA
**Funcionalidad:** Buen diseño tal que las funcionalidades asignadas tengan un buen funcionamiento al momento de interactuar con este.

**Mantenible:** Que tenga buen funcionamiento y a su vez que se pueda seguir actualizando para un mejor funcionamiento del software.

**Confiablidad:** No debe causar daños físicos o económicos en el caso de fallos.

**Seguridad:** El software contara con seguridad mediante encriptación de contraseña la cual estará basada mediante h5 la cual nos ofrece un servicio de encriptación para proteger a los usuarios de ataques a su cuenta o que la contraseña sea más segura si se desea extraer desde la base de datos, razón por la que se eligió el tipo de encriptación. 

**Eficiencia:** El sistema no debe desperdiciar los recursos del sistema.

**Expansibilidad:** Mantendrá la expansibilidad necesaria para facilitar ese proceso de desarrollar versiones posteriores.

**Portabilidad:** El sistema se desarrollara mediante PHP, MYSQL Y JAVASCRIPT, ya que al crear la página mediante estos componentes será un sistema más confiable y con mejor funcionalidad.

 **Reutilización:** El sistema puede transferirse de un sistema a otro.

# INTERFAZ GRAFICA DE LA APLICACIÓN 
## Prototipo (Mockups) en ADOBE XD 
En la ventana principal de nuestra aplicación se encontraran las ubicaciones de los locales registrados desde nuestra aplicación. 
![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/1.png)


El usuario podrá logearse  mediante un usuario que el haya creado o bien acceder desde las opciones que se ofrecen en nuestra aplicación mediante FACEBOOK o GMAIL.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/2.png)

Si el usuario cuenta con algún local y desea darse a conocer entonces tendremos la opción de REGISTRAR LOCAL en la cual describirá ubicación, descripción, nombre de usuario con la cual le permitirá  poder fijar ubicación y más detalles del local. De igual manera se cuenta con la opción de un usuario normal, la cual es el consumidor.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/3.png)

 Si el usuario cuenta con local entonces contaremos con la siguiente ventana donde el usuario que desea dar a conocer el local pondrá los datos que se le pide. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/4.png)

Una vez que el usuario se haya registrado y logeado tendremos la siguiente ventana donde tendrá las opciones de mostrar detalladamente el local dando referencias de su local.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/5.png)


Por último el usuario del local fijara los horarios en el que abren el local, tendrá la opción de poner si cuenta con servicio a domicilio o no, y los días que está abierto el local.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/6.png)

 Como último punto es como se muestra al usuario normal al momento de buscar algún local fijado o registrado desde nuestra aplicación donde el usuario tendrá la opción de ver los horarios, el menú del local, los días y una breve reseña del local. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/7.png)

Actualización de la aplicación 
Conforme a los primeros diseños que se habían realizado para la aplicación y en su primera etapa de desarrollo de ha decido actualizar nuestra aplicación para esta segunda etapa de desarrollo.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/8.png)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/9.png)

De igual manera se actualizo la vista de Home para cuando el usuario acceda a su cuenta.
 
![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/10.png)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/11.png)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/12.png)


Creamos una opción de perfil para que el usuario pueda modificar el nombre y asignar una foto para su perfil de usuario. 


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/13.png)


De igual manera creamos una opción para que el usuario pueda modificar su contraseña si es que así lo desea. 


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/14.png)

DIAGRAMA DE CLASES
El diagrama de clase es un tipo de diagrama que nos permite realizar una estructura donde se describimos con los puntos más importantes con la cual contara nuestro software y la cual será base fundamentar para el buen funcionamiento, para el desarrollo de nuestra aplicación el diagrama de clases queda de la siguiente manera.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/15.png)


DIAGRAMA DE SECUENCIA 
El diagrama de secuencia es un tipo de diagrama usado para modelar interacción entre objetos en un sistema según sea su funcionalidad de dicho sistema, en este caso el diagrama de secuencias del proyecto es el siguiente:


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/16.png)

Vista de Datos (Diagrama Relacional)


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/17.png)


DIAGRAMA DE COMPONENTES

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/18.png)


DIAGRAMA DE ESTADOS


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/19.png)

DIAGRAMA DE DESPLIEGUE 
Los diagramas de despliegue se utilizan para visualizar los procesadores nodos/dispositivos de hardware de un sistema, los enlaces de comunicación entre ellos y la colocación de los archivos de software en ese hardware. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/20.png)


# MODELO VISTA CONTROLADOR

Es un estilo de arquitectura de software que separa los datos de una aplicación, la interfaz de usuario, y la lógica de control en tres componentes distintos.
* 	El Modelo que contiene una representación de los datos que maneja el sistema, su lógica de negocio, y sus mecanismos de persistencia.
* 	La Vista, o interfaz de usuario, que compone la información que se envía al cliente y los mecanismos interacción con éste.
* 	El Controlador, que actúa como intermediario entre el Modelo y la Vista, gestionando el flujo de información entre ellos y las transformaciones para adaptar los datos a las necesidades de cada uno.

## El modelo es el responsable de:
*	Acceder a la capa de almacenamiento de datos. Lo ideal es que el modelo sea independiente del sistema de almacenamiento.
*	Define las reglas de negocio (la funcionalidad del sistema). Un ejemplo de regla puede ser: "Si la mercancía pedida no está en el almacén, consultar el tiempo de entrega estándar del proveedor".
*	Lleva un registro de las vistas y controladores del sistema.
*	Si estamos ante un modelo activo, notificará a las vistas los cambios que en los datos pueda producir un agente externo (por ejemplo, un fichero por lotes que actualiza los datos, un temporizador que desencadena una inserción, etc.).


## El controlador es responsable de:
*	Recibe los eventos de entrada (un clic, un cambio en un campo de texto, etc.).
*	Contiene reglas de gestión de eventos, del tipo "SI Evento Z, entonces Acción W". Estas acciones pueden suponer peticiones al modelo o a las vistas. Una de estas peticiones a las vistas puede ser una llamada al método "Actualizar ()". Una petición al modelo puede ser "Obtener_tiempo_de_entrega ( nueva_orden_de_venta )".
## Las vistas son responsables de:
*	Recibir datos del modelo y los muestra al usuario.
*	Tienen un registro de su controlador asociado (normalmente porque además lo instancia).
*	Pueden dar el servicio de "Actualización ()", para que sea invocado por el controlador o por el modelo (cuando es un modelo activo que informa de los cambios en los datos producidos por otros agentes).

**Capa de Interfaz Gráfica:** Es la capa que presenta todo lo que el usuario puede observar, interactuar, utilizar, consultar datos del sistema. Dependiendo el tipo de usuario, la interacción con el sistema se restringe y la interfaz cambia.

**Capa de Lógica:** En esta capa se reciben las llamadas al sistema para realizar la conexión entre la interfaz gráfica y la base de datos.

**Capa de Persistencia:** Esta permite las conexiones de la base de datos con la interfaz gráfica, es la que ejecutan el comando de llamas al sistema.


# INTERFAZ
Autenticación de usuario, se exigen dos requerimientos de información para ingresar al sistema correo electrónico y contraseña. Ingresar usuario y contraseña, de no estar registrado acceder a registro crear cuenta

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/21.png)


# Aplicación de la metodología SCRUM para el desarrollo
Al implementar la metodología SCRUM se tiene como objetivo desarrollar la aplicación de una manera ágil generando entregas incrementales en lugar de realizar una planificación y ejecución completa del desarrollo del software. 
Para el desarrollo de la aplicación web que permitirá el cálculo automático de horas extra para los conductores de una empresa de transporte se definió la metodología ágil scrum, la cual acelerará las entregas del proyecto para así suplir de manera rápida la necesidad que tiene esta empresa.

## Estructura
El documento se divide en una serie de capítulos que a su vez se subdividen en apartados. Los
Capítulos son los siguientes:
1. 	Introducción: da una visión global del proyecto, exponiendo los objetivos a alcanzar, 	él porque de la realización de este proyecto y el contexto.
1. 	Análisis del sistema: es un estudio previo al desarrollo en el cual se detalla las 	propiedades del sistema y los elementos que se deben desarrollar.
1. 	Desarrollo del sistema: en este capítulo se detalla todo lo relativo al propio desarrollo 	del proyecto.
1. 	Planificación y presupuesto: se expone la planificación previa basada en las 	estimaciones para la duración del proyecto y se realiza un pequeño análisis 	económico de éste para hallar el coste final de su realización.
1. 	Conclusiones: último capítulo del documento en el cual se plasman las conclusiones 	extraídas después de la finalización del proyecto, tanto personales como de 	resultados.

También se proponen desarrollos futuros que enriquezcan al sistema
Scrum es una metodología ágil y flexible para gestionar el desarrollo de software, cuyo principal objetivo es maximizar el retorno de la inversión para su empresa (ROI). Se basa en construir primero la funcionalidad de mayor valor para el cliente y en los principios de inspección continua, adaptación, auto-gestión e innovación. Con la metodología Scrum el cliente se entusiasma y se compromete con el proyecto dado que lo ve crecer iteración a iteración. Asimismo le permite en cualquier momento realinear el software con los objetivos de negocio de su empresa, ya que puede introducir cambios funcionales o de prioridad en el inicio de cada nueva iteración sin ningún problema.
Esta metódica de trabajo promueve la innovación, motivación y compromiso del equipo que forma parte del proyecto, por lo que los profesionales encuentran un ámbito propicio para desarrollar sus capacidades. 

# Beneficios
•	**Cumplimento de expectativas:** El cliente establece sus expectativas indicando el valor que le aporta cada requisito / historia del proyecto, el equipo los estima y con esta información el Product Owner establece su prioridad. De manera regular, en las demos de Sprint el Product Owner comprueba que efectivamente los requisitos se han cumplido y transmite se feedback al equipo.

•	**Flexibilidad a cambios:** Alta capacidad de reacción ante los cambios de requerimientos generados por necesidades del cliente o evoluciones del mercado. La metodología está diseñada para adaptarse a los cambios de requerimientos que conllevan los proyectos complejos.
•	Reducción del Time to Market: El cliente puede empezar a utilizar las funcionalidades más importantes del proyecto antes de que esté finalizado por completo.

•	**Mayor calidad del software:** La metódica de trabajo y la necesidad de obtener una versión funcional después de cada iteración, ayuda a la obtención de un software de calidad superior.

•	**Mayor productividad:** Se consigue entre otras razones, gracias a la eliminación de la burocracia y a la motivación del equipo que proporciona el hecho de que sean autónomos para organizarse.

•	**Maximiza el retorno de la inversión (ROI):** Producción de software únicamente con las prestaciones que aportan mayor valor de negocio gracias a la priorización por retorno de inversión.

•	**Predicciones de tiempos:** Mediante esta metodología se conoce la velocidad media del equipo por sprint (los llamados puntos historia), con lo que consecuentemente, es posible estimar fácilmente para cuando se dispondrá de una determinada funcionalidad que todavía está en el Backlog.

•	**Reducción de riesgos:** El hecho de llevar a cabo las funcionalidades de más valor en primer lugar y de conocer la velocidad con que el equipo avanza en el proyecto, permite despejar riesgos eficazmente de manera anticipada. 

# Sprint #1
En el sprint #1 hemos llevado un control sobre los tiempos de diseño y control de tiempo mediante un scrum. 
 ## Front-End 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/22.png)


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/23.png)


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/24.png)


En el sprint #1 también contamos con un Scrum de los tiempos de desarrollo de la parte del Back-End, en la cual incluye reuniones que se realiza constantemente con el equipo de desarrollo. 
## Back-End 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/25.png)


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/26.png)


Para crear nuestra aplicación vamos a utilizar y crear archivos que nos permitirá navegar entre los archivos y así cargar las rutas que definiremos para cada ventana que deseemos navegar, por lo que utilizaremos un modelo conocido como MVC (MODELO-VISTA-CONTROLADOR.). 
![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/27.png)

A continuación mostramos la manera en la que se carga un controlador para luego poder visualizar nuestra vista.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/28.png)

En la parte de modelo es donde se ejecutara todo el código QUERY de MYSQL como la carga de datos del formulario en nuestra aplicación y es donde hará el proceso de inserción a la base de datos.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/29.png)

En el modelo de vista cargamos todos los archivos que se cargaran para que pueda ver el usuario cuando navegue en nuestra aplicación.
![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/30.png)


Por ultimo realizamos prueba de nuestra aplicación que ya está en la web

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/31.png)


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/32.png)

El cliente podrá registrarse o crear un nuevo usuario con características de su negocio. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/33.png)

Como podemos al registrar un nuevo usuario al igual que el local podemos ver que nuestro registro se almaceno correctamente a nuestra base de datos que tenemos de manara remota en Amazonaws.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/34.png)

Visualizamos nuestra base de datos y podemos observar que el usuario se almaceno correctamente a nuestra base de datos y con la contraseña encriptada. 
Como podemos ver al cargar un usuario tenemos acceso a nuestra página principal


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/35.png)

# Sprint #2 
En nuestro sprint #2 hemos mejorado y trabajado en partes del diseño y la mejora de aplicación tanto en el Front-End y en el Back-End. Es por eso que retomamos el Scrum para medir los tiempos de rediseño y codificación para la aplicación.  
## Front-End 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/36.png)


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/37.png)


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/38.png)


En el sprint #2 retomamos el Scrum del Back-End para reestructurar el código y mejorar la codificación de nuestra aplicación.  
## Back-End

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/39.png)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/40.png)

# Diseño de la aplicación final. 
Se rediseño la aplicación por lo que nuestra página de inicio estará de la siguiente manera cuando el usuario acceda a nuestro link. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/41.png)

Al login solo le hizo un pequeño ajusto en la parte de redirección al registro. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/42.png)

Por ultimo a la venta de registrar se le modifico ya que solo queremos que el usuario registre un nombre de usuario y contraseña. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/43.png)

La ventana principal después del logeo será la siguiente y como de inicio cargara la vista home o Dashboard. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/44.png)

Contaremos con una sección de Historial donde el usuario podrá ver los productos que registre para su local.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/45.png)

En nuestra siguiente sección será la parte donde el usuario fijara el local y de donde se encuentra el negocio. 
![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/46.png)

Tendremos un panel para que el usuario pueda poner definir un nombre y una foto de perfil para que sea más amigable su instancia en la aplicación. 
![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/47.png)

De igual manera tendremos una sección la cual le permitirá al usuario cambiar su contraseña por si no quiere seguir con el que se registró inicialmente. 
![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/48.png)

# Codificación de Front-End 
En la parte d front-end codificamos y diseñamos nuestras páginas web como se muestra a continuación.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/49.png)


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/50.png)


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/51.png)

# Codificación Back-End
Tenemos todos los componentes para el funcionamiento de SQL asi como las vistas en nuestras páginas web.
 
![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/52.png)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/53.png)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/54.png)

En nuestra siguiente imagen es donde se realiza toda la parte de autentificación de los usuarios al momento de logearse con el nombre de usuario y contraseña. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/55.png)

Contamos con un archivo Js la cual es donde definimos las funciones y operaciones que se realizaran como en nuestro caso al momento que se registre, el usuario no exista etc. Son funciones para ser más intuitivo la aplicación.  

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/56.png)


Tenemos un archivo muy importante la cual nos permitió hacer muchas correcciones a nuestra aplicación siendo de mucha ayuda ya que es como hemos encontrado todos los bugs que íbamos generando a través del desarrollo de nuestra aplicación, y cómo podemos observar en la siguiente imagen obtuvimos un total de 32,628 errores. La cual logreamos completar y hacer que la aplicación final no tuviera fallas cuando se le entregue al usuario final.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/57.png)


# Resultado final
Hemos pruebas finales para comprobar si es funcional la aplicación. Hacemos un logeo para comprobar funcione nuestra aplicación y al momento de hacer el logeo nuestra sección de home  nos carga exitosamente. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/58.png)

Si nos dirigimos a la sección de Historial nos carga perfectamente y nos muestra información que hemos agregado y comprobamos que los datos se cargar perfectamente que están almacenados en nuestra base de datos. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/59.png)

Si nos dirigimos a la pare de Mapa podemos ver que nuestro mapa nos carga exitosamente que es donde el usuario podrá definir su ubicación del local.
Nota: En la parte del mapa esta en desarrollo y en investigación para su implementación. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/60.png)
 
En nuestro panel de usuario que es el perfil es donde hemos definido un nombre y hemos cargado una foto la cual este se carga exitosamente al igual que el nombre y si podemos observar en la parte inferior izquierda se nos muestra el nombre y la foto de perfil. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/61.png)

En nuestra sección de Password nos carga bien nuestra interfaz para que el usuario cuando desee pueda modificar su contraseña si lo desea. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/62.png)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/Proyecto%20final/63.png)

 
# Conclusión 
Una vez realizado el desarrollo de la documentación sobre nuestra aplicación y la arquitectura del software que lo compondrá para su desarrollo, podemos decir que un buen diseño de interfaz y del  alcance que este tendrá. En el diseño de la aplicación se realizó una buena interfaz con funcionalidades amigables y que al usuario le sea agradable para que este sea llamativo y el usuario pueda y quiera volver a utilizar nuestra aplicación a futuro. De igual manera hemos diseñado la estructura de base de datos que es la base más importante de todo software, la cual la hemos diseño en el software de architec en el cual se definieron las variables más importantes con las cuales trabajara nuestra aplicación.
Cabe recalcar que este es un prototipo y que primero se llevara a cabo en una plataforma web, con la cual se trabajara con el prototipo actual y de igual manera con la estructura de base de datos que hemos diseñado para la aplicación, conforme avancemos en la materia lo iremos actualizando con mejores funcionalidades que para el usuario se le haga mejor y pueda contar con la tecnología actual.
El proyecto se estará trabajando desde un repositorio de forma local donde se estarán subiendo los códigos con la que se desarrollara la aplicación, código php con el que se estará trabajando y es un lenguaje de alto nivel, de igual manera con el modelo vista controlador (MVC), HTML, CSS, H5 y demás componentes para el desarrollo de la aplicación, como último punto se estará subiendo la aplicación a un servidor para encontrarlo en línea, el servidor donde se cargara la aplicación será HERUKO.