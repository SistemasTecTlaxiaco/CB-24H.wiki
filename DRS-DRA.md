## INTRODUCCIÓN 
 
La tecnología es una de las herramientas que más son utilizadas hoy en día, estas nos facilitan el acceso a la información incluso la elaboración de muchas actividades cotidianas, es por ello que todos acuden a ella, y aprovechando la tecnología con la que se cuenta, se decidió elaborar un proyecto pensando en los habitantes de Tlaxiaco que decidan convivir con amigos o familiares, guiándose en esta aplicación al obtener información de los establecimientos registrados donde se ofrecen los servicios de bebidas alcohólicas, aperitivos, cafés, entre otros, mostrando la información de estos locales ayudando a estos usuarios para la toma de una buena decisión. Esta aplicación abarca a los establecimientos ubicados en el centro de la Heroica Ciudad de Tlaxiaco, ayudando a la vez a estos a darse a conocer más entre la población, y promoviendo el uso de las tecnologías.
Mediante este documento se pretende realizar un informe sobre todos los puntos generales con las cuales se aplicarán en la aplicación y la forma en la que estará estructurara o bien la arquitectura de la aplicación como el prototipo, diseño (mockups) y la actualización de este mismo, la base de datos ya no se le realizara ninguna modificación ya que la estructura ya está definida, codificación, etc. De igual manera vamos a comprender la estructura del MODELO VISTA CONTROLADOR o bien MVC con la cual vamos a trabajar para estructurar nuestra aplicación y de igual manera conocer que es MVC y para que nos sirve este modelo. También se documentará la codificación del Front-End y el Back-End del desarrollo de la aplicación que será desarrollado mediante arquitectura MVC y realizar pruebas para que la aplicación sea funcional.

### 1.	PARTICIPANTES DEL PROYECTO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img1.1.jpg)

### DESCRIPCIÓN 
Con la creación de CB-24H se pretende facilitar al usuario la selección de se café-bar de su preferencia, esto con la intención de brindar mayor información de los establecimientos localizados en la Ciudad de Tlaxiaco, este funcionara con internet en el cual el usuario debe de crearse una cuenta.
Cuenta para usuarios que cuentan con un establecimiento, este usuario registrara datos referentes a su establecimiento, dirección, menú, fotografías, etc.
Cuenta para usuario normal, este usuario podrá acceder a información de los establecimientos registrados en la plataforma donde podrá ver los servicios con las que estos establecimientos cuenta.

### OBJETIVO DEL SISTEMA

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img1.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img2.jpg)

### OBJ-01 GESTIÓN DE DATOS DEL ESTABLECIMIENTO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img3.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img4.jpg)

### OBJ-02 GESTIÓN DE DATOS DE LOS DUEÑOS DE ESTABLECIMIENTOS. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img5.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img6.jpg)

### OBJ-03 GESTIÓN DE INFORMACIÓN DE USUARIOS.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img7.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img8.jpg)

### CONTRATO DE LANZAMIENTO DEL EQUIPO DE DESARROLLO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img9.jpg)

Asistentes: 
* Ana Laura Aparicio Hernández 
* Elvis Cruz Bautista 
* María Concepción García Castro 
* Samuel José Antonio 
* Alexis Vásquez 

Orden del día 
* Presentación del proyecto 
* Comunicación de las ventajas 
* Ejemplo de funcionamiento 
* Costos 
* Fecha de inicio de lanzamiento 
* Fecha de pruebas 
* Fecha de entrega 

Desarrollo 
* Siendo las 14:00 horas, se lleva a cabo la reunión en donde se tratarán uno a uno los puntos antes mencionados para la realización y entrega de este software.
* Ana Laura Aparicio explica de manera detallada el objetivo de esta aplicación mostrando al cliente a ventaja que este sistema le traerá a su negocio. 
* María Concepción se encarga de mostrarle la forma de manejo de este sistema, explicándole los pasos a seguir para poder utilizarlo de manera teórica. 
* Elvis Cruz Bautista se encarga de mostrarle de una manera dinámica el funcionamiento, creando un usuario de prueba para el cliente. 
* Samuel José se encarga de terminar los detalles y darle el presupuesto para poder adquirir este sistema. 
* Se llega a un acuerdo del precio y de las fechas para lanzar este sistema a manera que se adapte a la necesidad del cliente. 
* Se acuerda de una fecha de entrega del sistema. 
* Se acuerda fecha de capacitación para que el cliente pueda manejar el sistema. 
* Se acuerdan fechas para los pagos de este sistema, y la forma en la que este se realizará. 
* Se acuerda el tiempo de garantía que se le proporcionara para cualquier detalle técnico. 
* Se establece una fecha y clausulas para proceder a elaborar el. Contrato donde se regirá todo lo anteriormente te platicado. 

> ACTA DE REUNION
> REGISTRO DE ASISTENTES


![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img10.jpg)

2.	ITEM DE LOS REQUISITOS DEL SISTEMA

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img11.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img12.jpg)

RI-01: INFORMACIÓN DE ESTABLECIMIENTO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img13.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img14.jpg)


RI-02 INFORMACIÓN DEL DUEÑO DEL ESTABLECIMIENTO
 
![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img15.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img16.jpg)

RI-03 INFORMACIÓN DE USUARIOS 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img17.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img18.jpg)

4.2 REQUISITOS FUNCIONALES (DIAGRAMA) 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img19.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img20.jpg)

RF-01 REGISTRAR AL DUEÑO DEL LOCAL 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img21.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img22.jpg)

RF-02 REGISTRAR AL USUARIO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img23.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img24.jpg)

RF-03 REGISTRAR ESTABLECIMIENTO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img25.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img26.jpg)

RF-04 ACTUALIZAR ESTABLECIMIENTO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img27.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img28.jpg)

RF-05 MOSTRAR ESTABLECIMIENTO Y SU INFORMACIÓN 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img29.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img30.jpg)

RF-06 ELIMINAR ESTABLECIMIENTO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img31.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img32.jpg)

RF-07 ELIMINAR DUEÑO DEL LOCAL 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img33.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img34.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img35.jpg)

RF-08 REGISTRARSE EN LA APP

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img36.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img37.jpg)

RF-10 CONSULTAR INFORMACIÓN DEL LOCAL

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img38.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img41.jpg)

RF-11 CALIFICAR ESTABLECIMIENTO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img40.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img43.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img44.jpg)

RF-12 INGRESAR INFORMACIÓN PERSONAL

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img45.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img46.jpg)

RF-13 INGRESAR INFORMACIÓN DEL ESTABLECIMIENTO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img47.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img48.jpg)

RF-14 MODIFICAR INFORMACIÓN DEL ESTABLECIMIENTO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img49.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img50.jpg)


4.2.1 DIAGRAMAS DE CASO DE USO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img51.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img52.jpg)

4.2.2 DEFINICIÓN DE ACTORES 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img53.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img54.jpg)

4.2.3 CASOS DE USO DEL SISTEMA

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img55.jpg)

<<SUBSISTEMA GESTIÓN DUEÑO LOCAL>> RF-01 REGISTRAR AL DUEÑO DEL LOCAL 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img56.jpg)


RF-03 REGISTRAR ESTABLECIMIENTO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img57.jpg)

RF-04 ACTUALIZAR ESTABLECIMIENTO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img58.jpg)

RF-06 ELIMINAR ESTABLECIMIENTO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img59.jpg)

RF-07 ELIMINAR DUEÑO DEL LOCAL 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img60.jpg)

RF-12 INGRESAR INFORMACIÓN PERSONAL. 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img61.jpg)

RF-13: INGRESAR INFORMACION DEL ESTABLECIMIENTO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img62.jpg)

RF-14: MODIFICAR INFORMACION DEL ESTABLECIMIENTO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img63.jpg)



<<SUBSISTEMA GESTIÓN DE USUARIOS>> 
RF-02: REGISTRAR USUARIO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img64.jpg)

RF-05: MOSTRAR ESTABLECIMIENTO Y SU INFORMACION

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img65.jpg)

RF-08: REGISTRARSE EN LA APP 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img66.jpg)

RF-09: CONSULTAR LOCALES EN LA APP 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img67.jpg)

RF-10: CONSULTAR INFORMACION DEL LOCAL 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img68.jpg)

RF-11: CALIFICAR ESTABLECIMIENTO 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img69.jpg)


4.3 REQUISITOS NO FUNCIONALES

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img70.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img71.jpg)


RNF-01: SEGURIDAD

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img72.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img73.jpg)


RNF-02 TIEMPO DE RESPUESTA

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img74.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img75.jpg)

RNF-03 PORTABILIDAD 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img76.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img77.jpg)

RNF-04 ROBUSTEZ 

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img78.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img79.jpg)

RNF-05 INTEROPERABILIDAD

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img80.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img81.jpg)

RNF-06 FIABILIDAD

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img82.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img83.jpg)

RNF-07 USABILIDAD

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img84.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img85.jpg)



3.	MATRIZ DE TRAZABILIDAD

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img86.jpg)


### CONTRATO DE LANZAMIENTO DEL EQUIPO DE DESARROLLO

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img9.jpg)

Asistentes: 
* Ana Laura Aparicio Hernández 
* Elvis Cruz Bautista 
* María Concepción García Castro 
* Samuel José Antonio 
* Alexis Vásquez 

Orden del día 
* Presentación del proyecto 
* Comunicación de las ventajas 
* Ejemplo de funcionamiento 
* Costos 
* Fecha de inicio de lanzamiento 
* Fecha de pruebas 
* Fecha de entrega 

Desarrollo 
* Siendo las 14:00 horas, se lleva a cabo la reunión en donde se tratarán uno a uno los puntos antes mencionados para la realización y entrega de este software.
* Ana Laura Aparicio explica de manera detallada el objetivo de esta aplicación mostrando al cliente a ventaja que este sistema le traerá a su negocio. 
* María Concepción se encarga de mostrarle la forma de manejo de este sistema, explicándole los pasos a seguir para poder utilizarlo de manera teórica. 
* Elvis Cruz Bautista se encarga de mostrarle de una manera dinámica el funcionamiento, creando un usuario de prueba para el cliente. 
* Samuel José se encarga de terminar los detalles y darle el presupuesto para poder adquirir este sistema. 
* Se llega a un acuerdo del precio y de las fechas para lanzar este sistema a manera que se adapte a la necesidad del cliente. 
* Se acuerda de una fecha de entrega del sistema. 
* Se acuerda fecha de capacitación para que el cliente pueda manejar el sistema. 
* Se acuerdan fechas para los pagos de este sistema, y la forma en la que este se realizará. 
* Se acuerda el tiempo de garantía que se le proporcionara para cualquier detalle técnico. 
* Se establece una fecha y clausulas para proceder a elaborar el. Contrato donde se regirá todo lo anteriormente te platicado. 

> ACTA DE REUNION
> REGISTRO DE ASISTENTES

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img10.jpg)

1.	PLANEACION 
La arquitectura de software tiene un rol muy importante en el desarrollo de software ya que mediante este nos basaremos para un buen desarrollo de la aplicación aplicando las funcionalidades correctamente como puede ser requisitos funcionales o no funcionales para mostrar una buena calidad de software al usuario y que el sistema sea seguro, confiable y que tenga un buen rendimiento. 
El sistema que pretendemos realizar será una aplicación hibrida ya que deseamos que se pueda acceder desde una plataforma web, como de igual manara desde un dispositivo móvil. Pero por el momento solo se desarrollará en la plataforma web. Para poder utilizar la aplicación web y tener acceso a nuestra plataforma solo los que deseen registrar o agregar algún local con el que cuenten solo serán los que podrán crear un registro en el cual pondrán los datos del usuario, nombre del local y la ubicación para que este puede visualizarse en el mapa con el que contaremos. Recalcando el software será de aplicación web, por lo que se ejecutará mediante una computadora accediendo desde nuestra página web.

OBJETIVOS DE LA ARQUITECTURA
Funcionalidad: Buen diseño tal que las funcionalidades asignadas tengan un buen funcionamiento al momento de interactuar con este. 
Mantenible: Que tenga buen funcionamiento y a su vez que se pueda seguir actualizando para un mejor funcionamiento del software. 
Confiablidad: No debe causar daños físicos o económicos en el caso de fallos. 
Seguridad: El software contara con seguridad mediante encriptación de contraseña la cual estará basada mediante h5 la cual nos ofrece un servicio de encriptación para proteger a los usuarios de ataques a su cuenta o que la contraseña sea más segura si se desea extraer desde la base de datos, razón por la que se eligió el tipo de encriptación.  
Eficiencia: El sistema no debe desperdiciar los recursos del sistema. 
Expansibilidad: Mantendrá la expansibilidad necesaria para facilitar ese proceso de desarrollar versiones posteriores 
Portabilidad: El sistema se desarrollará mediante PHP, MYSQL Y JAVASCRIPT, ya que al crear la página mediante estos componentes será un sistema más confiable y con mejor funcionalidad. 
 Reutilización: El sistema puede transferirse de un sistema a otro. 

ESTRUCTURA DE DESGLOSE DE PROYECTO
Es un gráfico en el que los elementos de trabajo críticos, actividades y tareas de un proyecto, se representan para retratar sus relaciones entre sí y con el proyecto en su conjunto. La naturaleza gráfica de la EDT puede ayudar a un gerente de proyecto a predecir los resultados basados en diversos escenarios, lo que contribuye a optimizar la toma de decisiones en todo lo relativo a procedimientos y cambios. Al crear una EDT, el director del proyecto define los objetivos clave primero y después identifica las tareas necesarias para alcanzar esas metas. 
El propósito de la estructura de desglose de trabajo es minimizar los errores, ganar en eficacia y asegurar un mejor control. Hay tres razones para utilizar una EDT:  
* Ayuda a ganar en precisión a la hora de definir y organizar el alcance del proyecto total. 
* Simplifica la asignación de responsabilidades y recursos, el seguimiento del proyecto y su control. 
* Contribuye a lograr una mejor estimación de los costos, los riesgos y los plazos, ya que se puede trabajar desde las tareas más pequeñas hasta el nivel global 
La mejor manera de estructurarlos es tomando en cuenta que el objetivo se muestra en la parte de arriba del gráfico, con detalles cada vez más específicos que van apareciendo a medida que se va descendiendo. Cuando se termina de completar, una EDT bien estructurada se asemeja a un diagrama de flujo en el que todos los elementos están conectados lógicamente, sin redundancias ni ausencias. Los elementos pueden ser prestados en forma de texto sin formato o como texto dentro de los cuadros.
A continuación, se muestra la Estructura de Desglose de Trabajo (EDT) de nuestro proyecto CB-24H, para esto fue necesario identificar cada una de las actividades previamente realizadas y así poder acomodarlas en cada una de las etapas, obteniendo como resultado el siguiente diagrama.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img87.jpg)

DIAGRAMA DE ACTIVIDADES DE GANTT
El diagrama de Gantt es una herramienta de gestión de proyectos en la que se recoge la planificación de un proyecto. Normalmente tiene dos secciones: en la parte izquierda se incluye una lista de tareas y, en la derecha, un cronograma con barras que representan el trabajo. Los diagramas de Gantt también pueden incluir las fechas de inicio y de finalización de las tareas, los hitos, las dependencias entre tareas y las personas asignadas.  
Se utilizan los diagramas de Gantt con tres fines principales: 
•	Crear y gestionar un proyecto completo: Los diagramas de Gantt sirven para visualizar los componentes básicos de un proyecto y para organizarlo en tareas más pequeñas y gestionables. 
•	Determinar la logística y las dependencias de las tareas: Los diagramas de Gantt se pueden utilizar para supervisar la logística de un proyecto. Las dependencias de tareas hacen que una tarea nueva solo pueda iniciarse una vez que se haya completado otra. 
•	Supervisar el progreso de un proyecto: A medida que los equipos registran el tiempo que van a dedicar a incidencias en el plan, puedes supervisar el estado de los proyectos y realizar los ajustes necesarios.
A continuación, se presenta el diagrama de Gantt de nuestro `proyecto CB- 24H

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img88.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img89.jpg)

PLAN DE CALIDAD

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img90.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img91.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img92.jpg)

TAREAS DEL PLAN DE CALIDAD

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img93.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img94.jpg)

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img95.jpg)


TEST CASE (TEST LINK)

Ya creado nuestra cuenta procedemos a agregar nuestro proyecto con la cual vamos a trabajar.
* Para agregar un proyecto nos dará por defecto la opción, a lo cual le daremos clic sobre el botón Agregar Proyecto.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img96.jpg)

* Seguido nos aparecerá la siguiente ventana en la cual le daremos un nombre a nuestro proyecto, así también una leve descripción y por último en la parte inferior encontraremos la opción de crear proyecto.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img98.jpg)

* Ya creado nuestro proyecto nos lo notificara.

![](https://github.com/SistemasTecTlaxiaco/CB-24H/blob/master/IMG1/img99.jpg)

