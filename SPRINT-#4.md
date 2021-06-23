> ##  DOCUMENTACION QUE SE HA REALIZADO DURANTE EL SPRINT #4
# Practica de Casos de Prueba

## **Contenido**
1. Objetivo	4
1. Descripción	4
1. Material	5
1. Procedimiento	5
1.	Leer el documento para calcular la complejidad ciclomática de login que se diseñó para el acceso al sistema.	5
2.	Diseñar el grafo de login para calcular la complejidad por medio de la técnica de las regiones y determinar el número de caminos que ejecuta el login.	10
3.	Utilizar las fórmulas matemáticas para determinar la complejidad ciclomática y determinar cuántos casos de prueba se debe hacer al login.	11
4.	Dar de alta una cuenta de Test rail para capturar el Caso de Prueba (Test Case).	11
5.	Redactar el Test Case en Test Rail.	14
5.1 Precondición	21
5.2 Paso 1, Paso 2, Paso 3.	21
5.3 Postcondición	22
6.	Se debe se correr el Test Case si hubiese algún error se captura una incidencia en GitHub en el Tablero de Kanban y se debe asignar el bug a algún miembro del equipo y arreglarlo	23
1. Resultados	26
1. Conclusión	27

## **Índice de imágenes**
1. Ilustración 1............................................................6
1. Ilustración 2............................................................7
1. Ilustración 3............................................................8
1. Ilustración 4............................................................8
1. Ilustración 5............................................................10
1. Ilustración 6............................................................11
1. Ilustración 7............................................................11
1. Ilustración 8............................................................12
1. Ilustración 9............................................................12
1. Ilustración 10............................................................13
1. Ilustración 11............................................................14
1. Ilustración 12............................................................15
1. Ilustración 13............................................................15
1. Ilustración 14............................................................16
1. Ilustración 15............................................................17
1. Ilustración 16............................................................17
1. Ilustración 17............................................................18
1. Ilustración 18............................................................19
1. Ilustración 19............................................................20
1. Ilustración 20............................................................20
1. Ilustración 21............................................................21
1. Ilustración 22............................................................22
1. Ilustración 23............................................................22
1. Ilustración 24............................................................23
1. Ilustración 25............................................................24
1. Ilustración 26............................................................24
1. Ilustración 27............................................................25
1. Ilustración 28............................................................25
1. Ilustración 29............................................................26
1. Ilustración 30............................................................27

## Objetivo
El objetivo de esta práctica es aprender el uso de técnicas que nos permitan definir la cantidad de pruebas que se deban realizar para poder entregar una aplicación de calidad que deje satisfecho a cualquier cliente, de acuerdo a la información teórica nos apoyaremos de fórmulas que nos permitan definir esta cantidad de casos, así mismo manejaremos algunas páginas o software en donde se pueda llevar un control o gestionar los casos de prueba que sean necesarios realizar, en este caso será TestRail la herramienta que nos ayudará a cumplir el objetivo.

## Descripción
TestRail es una solución de gestión de casos de prueba para aseguramiento de la calidad (QA) y equipos de desarrollo, que está diseñada para ayudar a los usuarios a organizar, gestionar y rastrear el proceso de prueba del software de la empresa. Permite a los usuarios gestionar todos los proyectos de prueba, paquetes, secciones y casos en una sola ubicación. Los casos de prueba se pueden organizar en paquetes y jerarquías y los historiales de casos de prueba completos permiten el seguimiento de todos los cambios para garantizar la transparencia. Se pueden gestionar todos los detalles de casos de prueba, incluidos los requisitos previos, los pasos y los resultados esperados y los usuarios pueden personalizar los campos de datos, adjuntar capturas de pantalla y archivos y usar el formato de texto enriquecido. Los casos de prueba se pueden seleccionar en función de varios filtros y los usuarios pueden ejecutar pruebas, registrar, agrupar, ordenar y filtrar resultados para enfocarse en consecuencias importantes. Todas las pruebas y proyectos pueden archivarse al finalizar, lo que permite a los usuarios revisar y auditar resultados previos con pruebas archivadas y protegidas contra modificaciones.

## Material
 	* Computadora.
        * Internet.
        * GitHub.
        * Página de TestRail (Software de gestión de casos de prueba TestRail - TestRail (gurock.com)).

## Procedimiento

1.	Leer el documento para calcular la complejidad ciclomática de login que se diseñó para el acceso al sistema.

## Caminos Básicos
Para conseguir adecuadamente el software conviene aplicar, además de las pruebas funcionales, algunas pruebas de tipo estructural (o de caja blanca), centrada en la implementación.
Existen varios tipos de pruebas estructurales, como son las que ejercitan todas las proposiciones del software bajo análisis, las que ejercitan todas las condiciones y las que ejercitan los caminos básicos.
Método de McCabe opera así:
* 	Convertir el código a un grafo de control.
* 	Calcular el número ciclomática y obtener la base de caminos.
* 	Preparar un caso de prueba para cada camino básico.



## Modelo de control
Los métodos estructurales o de caja blanca descansan sobre el código y la forma en que este se ejecuta instrucciones. Por ello el modelo está relacionado con el concepto de control en la ejecución del software, expresado por un grafo de control, sobre el cual se aplican diversos métodos.

**Grafo de control:** el modelo estructural debe cumplir lo siguiente.
* 	Existe un solo nodo inicial.
* 	Existe un solo nodo final.
* 	Cada nodo representa una secuencia de instrucciones, que puede ser vacía.
* 	La relación entre los nodos es una relación de “el control pasa a”.
* 	Un nodo puede tener uno o dos sucesores.
* 	Un nodo puede tener uno o muchos antecesores.
* 	Un nodo tendrá dos sucesores si existen dos caminos posibles, dependiendo de una condición.
* 	Los casos de for, while, until y case se pueden reducir a grupos de nodos con dos sucesores.
Por el tipo de relación, se le llama grafo de control.

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/1.png)

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/2.png)

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/3.png)

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/4.png)

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/5.png)

## 2.	Diseñar el grafo de login para calcular la complejidad por medio de la técnica de las regiones y determinar el número de caminos que ejecuta el login.
De acuerdo al login implementado en nuestro proyecto se definió el siguiente grafo en la cual vienen ilustrado los pasos a seguir para que un usuario se pueda loguear.

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/6.png)

## 3.	Utilizar las fórmulas matemáticas para determinar la complejidad ciclomática y determinar cuántos casos de prueba se debe hacer al login.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/n.png)

## 4.	Dar de alta una cuenta de Test rail para capturar el Caso de Prueba (Test Case).

Para realizar el caso de prueba ocupamos de TestRail en la cual crearemos una cuenta personal para ocupar los servicios de esta herramienta web.
* 	Para crear nuestra cuenta iremos al botón con la opción Prueba TestRail.

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/7.png)

* 	Una vez que le demos clic a la opción nos redirige a la siguiente ventana donde crearemos nuestra cuenta con los datos que nos pide, TestRail nos permitirá crear una cuenta para prueba gratuita de 14 dias.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/8.png)

*	Una vez creado nuestra cuenta nos mandará un mensaje a nuestro correo electrónico para confirmar la creación de nuestra cuenta, echo esto nos aparecerá el siguiente mensaje.

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/9.png)

*	Seguido de haber confirmado la creación de nuestra cuenta nos aparecerá el siguiente mensaje a lo cual ingresaremos nuestro nombre completo con la cual se creó la cuenta y habilitamos la casilla para que nos permita proseguir.

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/10.png)

## 5.	Redactar el Test Case en Test Rail.

Ya creado nuestra cuenta procedemos a agregar nuestro proyecto con la cual vamos a trabajar.
*	Para agregar un proyecto nos dará por defecto la opción, a lo cual le daremos clic sobre el botón **Agregar Proyecto**.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/11.png)

*	Seguido nos aparecerá la siguiente ventana en la cual le daremos un nombre a nuestro proyecto, así también una leve descripción y por último en la parte inferior encontraremos la opción de crear proyecto.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/12.png)
*	Ya creado nuestro proyecto nos lo notificara
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/13.png)
*	Después de unos segundos nos aparecerá una ventana de bienvenida y una pequeña recomendación.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/14.png)
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/15.png)
*	Ya leído la bienvenida y recomendación, nos dirigimos a la pestaña de casos de prueba y le damos clic al botón de Agregar sección.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/16.png)
*	Seguido nos aparecerá la siguiente ventana a la cual rellenaremos para agregar una sección. 
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/17.png)
*	Seguido procedemos a agrega un caso de prueba de la siguiente manera y también nos daremos cuenta se agregó nuestra sección.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/18.png)
*	Cuando le demos clic al botón de Agregar casos de prueba nos aparecerá lo siguiente y rellenamos el recuadro remarcado de la siguiente manera
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/19.png)

## 5.1 Precondición
Para esta parte nos dirigimos al recuadro remarcado donde insertaremos la o las condiciones previas.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/20.png)

## 5.2 Paso 1, Paso 2, Paso 3.
Para esta parte insertaremos los pasos necesarios para ejecutar el caso de prueba.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/21.png)

## 5.3 Postcondición
Insertaremos el resultado esperado después de ejecutar el caso de prueba ya rellenado todo le damos clic en el botón verde que dice Agregar casos de prueba.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/22.png)

Como podemos ver ya nos aparece los demás componentes de nuestro caso de prueba.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/23.png)
Entonces proseguimos a agregar las demás secciones con sus respectivos casos de prueba.

## 6.	Se debe se correr el Test Case si hubiese algún error se captura una incidencia en GitHub en el Tablero de Kanban y se debe asignar el bug a algún miembro del equipo y arreglarlo.
Una vez agregado los casos de prueba, nos dirigimos a la pestaña de EJECUCIÓN DE PRUEBAS Y RESULTADOS, donde encontraremos nuestro proyecto para poder realizar el caso de pruebas y le damos clic.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/24.png)

Este nos dirigirá a la siguiente ventana donde pasaremos a realizar las pruebas.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/25.png)

Le daremos clic sobre el siguiente recuadro.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/27.png)

En la parte inferior de las propiedades podremos encontrar la pestaña de **RESULTADOS & COMENTARIOS** con sus respectivos botones.
![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/28.png)

## Resultados 
Como podemos ver, nos marca un 67% de casos aprobados a lo cual se irá mejorando para poder dar un porcentaje más elevado.

![](https://github.com/SistemasTecTlaxiaco/Software_Proyecto/blob/master/Imagenes/29.png)

## Conclusión
Al elaborar esta práctica se cumple el objetivo definido inicialmente, llevando a cabo lo visto en la información teórica se elaboró el grafo de nuestra página web para posteriormente poder implementar el uso de la fórmula :v(G)=1+nps que es la que nos ayudó a conocer la complejidad ciclo matica, es decir la cantidad de casos de prueba necesarios a realizar para verificar la calidad y funcionalidad de nuestra página web, estos son los mismos casos de prueba que llevamos a cabo en TestRail, esta herramienta nos proporcionó mayor facilidad para gestionar todo el proceso de prueba de nuestro proyecto, desde los detalles de los casos de prueba, los requisitos previos, los pasos a realizar y los resultados esperados, esta herramienta es bastante útil para cualquier proyecto de este tipo ya que como se mencionó nos permite gestionar adecuadamente para poder entregar al cliente final un sistema bien elaborado, con una correcta funcionalidad, por ello es importante familiarizarse con este tipo de herramientas que como vimos es muy interesante y no es nada complejo, y estas nos estarán brindando el soporte necesario en los futuros proyectos que se planteen y se lleguen a elaborar.

