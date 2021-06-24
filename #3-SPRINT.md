# Contenido 
Tabla de ilustración

Objetivo
	
Descripción
	 
Material
	 
Procedimiento	 
1. Aplicación Web Responsiva	
2. Modelo arquitectónico MVc (Modelo Vista Controlador)	 
3. Seguridad de App con sesiones en PHP y encriptación de datos	 
4. Convertir los requisitos funcionales a Historias de Usuario	 
5. Aplicación de la metodología SCRUM para el desarrollo del login y el sistema a desarrollar	
6. Diseñar y mejorar el mockup que fue realizado en el sprint anterior, validarlo con 	
el cliente	
7. Configuración de ambiente local con Xampp y git para codificar el login en computadoras locales
8. Configuración de ambiente remoto con GitHub y Heroku	
Resultados	
9. Probar el login final y validar con el cliente final	
Conclusión
Fuentes bibliográficas	

TABLA DE ILUSTRACIÓN 
1. ILUSTRACIÓN 1	
2. ILUSTRACIÓN 2 	 
3. ILUSTRACIÓN 3 	 
4. ILUSTRACIÓN 4 	 
5. ILUSTRACIÓN 5 	 
6. ILUSTRACIÓN 6 	 
7. ILUSTRACIÓN 7 	 
8. ILUSTRACIÓN 8 	 
9. ILUSTRACIÓN 9 	 
10. ILUSTRACIÓN 10 	 
11. ILUSTRACIÓN 11 	 
12. ILUSTRACIÓN 12 	 
13. ILUSTRACIÓN 13 	 
14. ILUSTRACIÓN 14 	 
15. ILUSTRACIÓN 15  
16. ILUSTRACIÓN 16 	 
17. ILUSTRACIÓN 17 	 
18. ILUSTRACIÓN 18 	 
19. ILUSTRACIÓN 19 	 
20. ILUSTRACIÓN 20 	 
21. ILUSTRACIÓN 21 	 
22. ILUSTRACIÓN 22 	 
23. ILUSTRACIÓN 23 	 
24. ILUSTRACIÓN 24 	 
25. ILUSTRACIÓN 25 	 
26. ILUSTRACIÓN 26 	 
27. ILUSTRACIÓN 27 	 
28. ILUSTRACIÓN 28 	 
29. ILUSTRACIÓN 29 	 
30. ILUSTRACIÓN 30 	 
31. ILUSTRACIÓN 31 	
32. ILUSTRACIÓN 32 	 
33. ILUSTRACIÓN 33 	 
34. ILUSTRACIÓN 34 	 
35. ILUSTRACIÓN 35 	 
36. ILUSTRACIÓN 36 	 
37. ILUSTRACIÓN 37 	 
38. ILUSTRACIÓN 38 	 
 	 
### Objetivo  
 
Llevar a cabo una página de nuestro proyecto CB-24H de manera responsiva. 

### Descripción  
 
Levara a cabo la investigación y documentación de los diferentes temas relacionados con una aplicación responsiva, así también los modelos y metodologías a ocupar para el desarrollo de una buena página web responsiva. 

### Material  
 
  * Internet  
*   Software Adobe XD 
*   Software XAMPP 
*   Plataforma github 
*   Una computadora 
 
### Procedimiento  
 
**1. Aplicación Web Responsiva **
El Diseño Web Responsivo o “Responsive Web Design” en inglés, es un término que se refiere a la capacidad de que un sitio o diseño web se adapte al tamaño de cualquier dispositivo (smartphone, tablet, laptop o computadora de escritorio). Los elementos web se colocan de forma que se adapten al ancho de cada dispositivo permitiendo una correcta visualización y una mejor experiencia de usuario.
 
El diseño web responsivo se hace posible gracias a la introducción de las “CSS Media Queries” en las propiedades de los estilos CSS 3. Las “Media Queries” son una serie de órdenes que se incluyen en la hoja de estilos que indica al documento HTML cómo debe comportarse en diferentes resoluciones de pantalla. El sitio Web detecta desde qué clase de dispositivo está accediendo el usuario y muestra la versión más optimizada para ese medio (teléfono inteligente, tableta o pc), reorganizando los elementos de la web e incluso discriminando algunos de ellos. 
Reconociendo los siguientes puntos: 

•	**Dispositivo:** en qué dispositivo se está mostrando en cada momento. 

•	**Tamaño de pantalla:** la anchura de su pantalla. 

•	**Navegador:** el navegador que está utilizando el visitante. 

En base a esto, un sitio web responsivo ajusta automáticamente el contenido. Como resultado, las páginas son claras, comprensibles y agradables de leer desde cualquier dispositivo. 

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/F-E1.png)

Las principales características de la web responsiva son: 

•	Ancho adaptable: Adaptación del ancho de la web al ancho del dispositivo que la accede, sin scroll horizontal. 

•	Reestructuración: Reacomodo de los elementos de la web dependiendo del ancho del dispositivo. 

•	Elementos: Cambio del aspecto de ciertos elementos de la web, como menú, botones e imágenes.
 
¿Por qué tener una página responsiva? 

•	Es recomendada por Google: El algoritmo de Google fue actualizado para dar mayor ranking de búsqueda a las páginas que estén elaboradas con un diseño responsivo. 

•	Una página, muchos dispositivos: Permite proveer una excelente experiencia al usuario desde cualquier dispositivo y tamaño de pantalla: teléfonos móviles, tabletas, laptops y computadoras de escritorio. 

•	Más sencillo, más económico: Permite tener un mejor SEO ya que se tienen las mismas URLs (direcciones) para móvil y web. Es más económica de administrar. Permite una descarga más rápida y adecuada en móviles.
 
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/F-E2.png)

**2. Modelo arquitectónico MVc (Modelo Vista Controlador) **

Es un estilo de arquitectura de software que separa los datos de una aplicación, la interfaz de usuario, y la lógica de control en tres componentes distintos. Se trata de un modelo muy maduro y que ha demostrado su validez a lo largo de los años en todo tipo de aplicaciones, y sobre multitud de lenguajes y plataformas de desarrollo. 
 
•	El **Modelo** que contiene una representación de los datos que maneja el sistema, su lógica de negocio, y sus mecanismos de persistencia. 

•	La **Vista**, o interfaz de usuario, que compone la información que se envía al cliente y los mecanismos interacción con éste. 

•	El **Controlador**, que actúa como intermediario entre el Modelo y la Vista, gestionando el flujo de información entre ellos y las transformaciones para adaptar los datos a las necesidades de cada uno. 

El modelo es el responsable de 

•	Acceder a la capa de almacenamiento de datos. Lo ideal es que el modelo sea independiente del sistema de almacenamiento. 

•	Define las reglas de negocio (la funcionalidad del sistema). Un ejemplo de regla puede ser: "Si la mercancía pedida no está en el almacén, consultar el tiempo de entrega estándar del proveedor". 

•	Lleva un registro de las vistas y controladores del sistema. 

•	Si estamos ante un modelo activo, notificará a las vistas los cambios que en los datos pueda producir un agente externo (por ejemplo, un fichero por lotes que actualiza los datos, un temporizador que desencadena una inserción, etc.). 

 El controlador es responsable de 

•	Recibe los eventos de entrada (un clic, un cambio en un campo de texto, etc.). 

•	Contiene reglas de gestión de eventos, del tipo "SI Evento Z, entonces Acción W". Estas acciones pueden suponer peticiones al modelo o a las vistas. Una de estas peticiones a las vistas puede ser una llamada al método "Actualizar ()". Una petición al modelo puede ser "Obtener_tiempo_de_entrega ( nueva_orden_de_venta )".  

Las vistas son responsables de 
 
•	Recibir datos del modelo y los muestra al usuario. 

•	Tienen un registro de su controlador asociado (normalmente porque además lo instancia). 

•	Pueden dar el servicio de "Actualización()", para que sea invocado por el controlador o por el modelo (cuando es un modelo activo que informa de los cambios en los datos producidos por otros agentes). 

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/F-E3.png)

1.	El usuario interactúa con la interfaz de usuario de alguna forma (por ejemplo, el usuario pulsa un botón, enlace, etc.) 
2.	El controlador recibe (por parte de los objetos de la interfaz-vista) la notificación de la acción solicitada por el usuario. El controlador gestiona el evento que llega, frecuentemente a través de un gestor de eventos (handler) o callback. 
3.	El controlador accede al modelo, actualizándolo, posiblemente modificándolo de forma adecuada a la acción solicitada por el usuario (por ejemplo, el controlador actualiza el carro de la compra del usuario). Los controladores complejos están a menudo estructurados usando un patrón de comando que encapsula las acciones y simplifica su extensión. 
4.	El controlador delega a los objetos de la vista la tarea de desplegar la interfaz de usuario. La vista obtiene sus datos del modelo para generar la interfaz apropiada para el usuario donde se refleja los cambios en el modelo (por ejemplo, produce un listado del contenido del carro de la compra). El modelo no debe tener conocimiento directo sobre la vista. Sin embargo, se podría utilizar el patrón Observador para proveer cierta indirección entre el modelo y la vista, permitiendo al modelo notificar a los interesados de cualquier cambio. Un objeto vista puede registrarse con el modelo y esperar a los cambios, pero aun así el modelo en sí mismo sigue sin saber nada de la vista. El controlador no pasa objetos de dominio (el modelo) a la vista, aunque puede dar la orden a la vista para que se actualice. Nota: En algunas implementaciones la vista no tiene acceso directo al modelo, dejando que el controlador envíe los datos del modelo a la vista. 
5.	La interfaz de usuario espera nuevas interacciones del usuario, comenzando el ciclo nuevamente. 

**3. Seguridad de App con sesiones en PHP y encriptación de datos.** 

Aunque con las sesiones y las cookies no se pueda quebrantar la seguridad de la aplicación de forma directa, mediante el robo de sesiones se pueden comprometer las cuentas de los usuarios, y si éstos tienen permisos especiales las consecuencias pueden ser peor de lo esperado. La mayoría de las veces PHP guardará una cookie en el ordenador del cliente llamado PHPSESSID (puede cambiarse al nombre que se desee) cuando se usen sesiones. Esta cookie guardará un valor, un identificador de sesión, que está asociado con algún tipo de datos en el servidor. Si el usuario tiene una sesión ID válida, los datos asociados con la sesión se incluirán en el superglobal array $_SESSION. Las sesiones pueden también transferirse a través de URL. En ese caso sería algo como _?PHPSESSID=id_aqui_. 

La sesión ID funciona de forma parecida a la llave de un cajón en un banco, con la que puedes acceder a lo que sea que haya en ese cajón. La llave de tu cajón puede ser robada al igual que puede serlo la sesión ID de usuarios (robada o interceptada). Cuando el atacante roba una sesión ID y trata de usarla para entrar en la aplicación como si fuera el verdadero usuario se le llama session hijacking. Cuando el atacante establece la sesión ID para la sesión de un usuario se denomina session fixation. Estos ataques no se pueden evitar en su totalidad, pero se pueden tomar medidas para prevenirlos. El problema de la seguridad en sesiones aumenta cuando se utiliza un hosting compartido, es decir, usar el mismo servidor que otros usuarios.
 
La administración de sesiones HTTP es una parte fundamental de la seguridad web. Algunas de las configuraciones más importantes que pueden manipularse en PHP son las siguientes:  

_session.cookielifetime = 0. El cero tiene un significado especial, les dice a los navegadores que no guarden una cookie permanentemente. Así pues, si se cierra el navegador, la sesión ID se borra inmediatamente. 

_session.usecookies = On y _session.use_onlycoockies = On. Aunque las HTTP cookies tienen algunos problemas, es la forma más recomendable de manejar sesiones. 

_session.use_strictmode = On. Esto previene al módulo de sesión iniciar una sesión ID sin inicializar. El módulo de sesión sólo acepta sesión ID válidas generadas por él mismo, rechazando cualquier sesión ID proporcionada por usuarios 

_session.cookiehttponly = On. Rechaza el acceso a la cookie de sesión vía JavaScript. Esto previene el robo de cookies a través de JavaScript injection. 
 
_session.cookiesecure = On. Permite el acceso a la cookie sesión ID sólo cuando el protocolo es HTTPS. Si tu aplicación es sólo HTTPS, es recomendable tener activada esta opción. 

_session.gcmaxlifetime = [elegir el menor posible]. Número de segundos tras los cuales los datos serán considerados basura y limpiados con posterioridad. Garbage Collection puede ocurrir al inicio de sesión mediante probabilidad. Esta opción no garantiza la eliminación de sesiones antiguas.  

_session.use_transsid = Off. El tener esta opción de manejo de session ID transparentes desactivada mejora la seguridad de sesiones eliminando la posibilidad de session ID injection y session ID leak.  

_session.referercheck = [tu url original]. Si está activada la opción anterior, session.use_transsid, el uso de esta opción es recomendable, ya que reduce el riesgo de ID injection. 

_session.cachelimiter = nocache. Asegúrate de que los contenidos HTTP no son cacheados para sesiones autentificadas. "private" suele usarse para cuando no hay ningún dato de seguridad en el contenido HTTP, y "public" cuando no contiene ningún dato privado en general. 

_session.hashfunction = "sha256". Una función hash más fuerte generará una session ID más fuerte. Cuanto más complejo sea el cifrado mejor: sha384, sha512... 

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/F-E4.png)

**4. Convertir los requisitos funcionales a Historias de Usuario **

Definimos historia de usuario como la menor unidad de trabajo, que se expresa como un beneficio para los usuarios. Habitualmente las escribimos utilizando la siguiente sintaxis:  

Como [personaje], quiero [conseguir algo] para [producir un beneficio]  

En las metodologías ágiles, y también en Scrum, las historias de usuario nos sirven para definir las características y funcionalidades de nuestra aplicación. En las metodologías ágiles las historias de usuario nos dan sentido al trabajo que se hace. 

Crear buenas historias de usuario nos ayuda a que todos los implicados puedan tomar las decisiones correctas durante la ejecución del trabajo. 

Las historias de usuario son una forma de definir un requisito con los objetivos que cada una sea: 

1.	Independiente: Debe ser totalmente atómica en su definición. 
2.	Negociable: Ambiguas en su enunciado para poder ser debatidas. La concreción vendrá dada por los criterios de validación. 
3.	Valorable: Es importante conocer el valor que aportan al proyecto, poder valorar la cantidad de trabajo que suponen para poder planificar y gestionar el proyecto. 
4.	Pequeña: Para poder hacernos una idea rápida una historia de usuario debería poderse llevar a cabo durante un tiempo superior a dos días e inferior a una semana. 
5.	Verificable: Es obligatorio verificar que el software cumple con la funcionalidad acordada, se hace mediante los criterios de validación. 

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/F-E5.png)

Para definir una historia de usuario debemos responder a las siguientes preguntas. ¿Quién se beneficia de esta historia de usuario? ¿Qué se quiere? ¿Cuál es el beneficio? Para responder estas tres preguntas de una forma clara y comuna en cada uno de los casos lo construiremos a partir de esta frase: "Como ROL quiero ALGO para poder BENEFICIO". Por ejemplo: 

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/F-E6.png)


