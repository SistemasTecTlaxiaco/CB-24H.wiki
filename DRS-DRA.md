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


