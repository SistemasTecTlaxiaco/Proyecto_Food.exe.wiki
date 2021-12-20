# PRACTICA FRONT END

### **INDICE**

DESCRIPCIÓN 

OBJETIVO

MATERIAL

POCEDIMIENTO

1. CREACIÓN DE LAS HISTORIAS DE USO 

Historias de uso del comensal

Historias de uso del establecimiento

2. PRODUCT BACKLOG

3. SPRINT PLANNING (SPRINT 1) 

EVIDENCIAS DE REUNION REALIZADA PARA EL SPRINT 1

4. SPRINT BACKLOG (SPRINT 1)

5. MOCKUPS RESULTANTES SPRINT 1

USO DEL MODELO VISTA CONTROLADOR

6. CODIFICACIÓN 

7. SPRINT REVIEW (SPRINT 1)

PRUEBAS DE FUNCIONAMIENTO 

8. SPRINT PLANNING (SPRINT 2) 

9. SPRINT BACKLOG (SPRINT 2)

EVIDENCIAS DE REUNION REALIZADA PARA EL SPRINT 2

10. MOCKUPS RESULTANTES DEL SPRINT 2 

11. CODIFICACIÓN

12. SPRINT REVIEW (SPRINT 2)

PRUEBAS DE FUNCIONAMIENTO

RESULTADOS Y CONCLUSIÓN

### **ÍNDICE DE ILUSTRACIONES**

Ilustración 1

Ilustración 2

Ilustración 3

Ilustración 4

Ilustración 5

Ilustración 6

Ilustración 7

Ilustración 8

Ilustración 9

Ilustración 10

Ilustración 11

Ilustración 12

Ilustración 13

Ilustración 14

Ilustración 15

Ilustración 16

Ilustración 17

Ilustración 18

Ilustración 19

Ilustración 20

Ilustración 21

Ilustración 22

Ilustración 23

Ilustración 24

Ilustración 25

Ilustración 26

Ilustración 27

Ilustración 28

Ilustración 29

Ilustración 30

Ilustración 31

Ilustración 32

Ilustración 33

Ilustración 34

Ilustración 35

Ilustración 36

Ilustración 37

Ilustración 38

Ilustración 39

Ilustración 40

Ilustración 41

Ilustración 42

Ilustración 43

Ilustración 44

Ilustración 45

Ilustración 46

Ilustración 47

Ilustración 48

Ilustración 49

Ilustración 50

Ilustración 51

Ilustración 52

Ilustración 53

Ilustración 54

Ilustración 55

Ilustración 56


## **DESCRIPCIÓN**

A través de la práctica se ocupan recursos previos como requisitos funcionales y no funcionales, para generar las historias de uso y así poder establecer una pila de trabajo, ya que se usa para el desarrollo del proyecto la metodología ágil SCRUM para administrar las actividades y llevar un buen control en los tiempos. Se implementa, además, el modelo vista controlador conociendo de antemano que su fundamento es la separación del código en tres capas diferentes, acotadas por su responsabilidad, en lo que se llaman Modelos, Vistas y Controladores.

Se pretende realizar el login sabiendo que en nuestro proyecto el inicio de sesión y registro se realiza con base en dos clientes; el establecimiento, por una parte, y el comensal por otra, dejando abierta la posibilidad de entrar a la página sin previo registro solo para explorar las opciones de forma rápida.

## **OBJETIVO**

* Generar la parte del Front-end del proyecto, basándonos en los mockups validados por el cliente.
* Ocupar la metodología SCRUM para determinar la pila de trabajo, organizando los sprints necesarios para la creación del login.
* Establecer las interfaces con el modelo vista controlador.

## **MATERIAL**

* Visual studio code.
* Xampp.
* Navegadores web.
* GitHub.
* Microsoft Teams.
* MySQL como base de datos.

## **POCEDIMIENTO**

### **1. CREACIÓN DE LAS HISTORIAS DE USO**

Con base en las platicas con el cliente y al visualizar los requerimientos documentados anteriormente, se generaron las siguientes historias de uso, identificadas por un número y letra (que diferencia la pertenencia al cliente-comensal (A) y al cliente-establecimiento (B)).

*************************************************

### **2. PRODUCT BACKLOG**

El Product Backlog o pila de producto en un proyecto que sigue la metodología Scrum consiste en una lista con todos los requerimientos iniciales del producto que se va a desarrollar. Se trata de una lista dinámica, que irá evolucionando a medida que lo hace el producto y el entorno del proyecto. La finalidad de crear esta lista no es otra que identificar las necesidades del producto para lograr su máxima utilidad. Esta lista de Product Backlog contiene la descripción de las tareas y subtareas que se van a realizar para la ejecución de cada requisito. Tareas que se organizarán en función de sus prioridades. Además, la pila de producto también indica una estimación del tiempo en la que cada tarea se va a desarrollar y el valor que cada una le da al producto.

A partir de las historias de uso, se generó el producto backlog, del que nos basaremos para ir retomando las actividades en los sprints. Aquí se listan por prioridad para generar la pila de pendientes según ese criterio.

*******************************************

### **3. SPRINT PLANNING (SPRINT 3)**
Es una reunión que se realiza al comienzo de cada Sprint donde participa el equipo Scrum al completo; sirve para inspeccionar el Backlog del Producto (Product Backlog ) y que el equipo de desarrollo seleccione los Product Backlog Items en los que va a trabajar durante el siguiente Sprint.

En este caso, para el sprint 3 considerando que ya se hicieron dos en unidades pasadas, se describe el sprint goal, sprint backlog, y atributos relacionados retomando para este sprint la historia de uso 11A, desglosando las actividades que conlleva su realización. La reunión para este sprint planning se llevó a través de Teams.

******************************************

### **4. SPRINT BACKLOG (SPRINT 3)**

En esta sección se defino el cómo se llevarán a cabo las actividades para cumplir con el sprint goal; se definen las tareas específicas, se asigna un estado, el responsable de la actividad y la sección a la que pertenece para tener una mejor organización.

### **5. MOCKUPS RESULTANTES SPRINT 3**

Para cumplir con las actividades designadas a este sprint, se crearon las diferentes ventanas en PHP, los archivos creados son los siguientes referentes al cliente comensal, contemplando la parte visual, la validación y las posibles rutas que podría tomar dependiendo la opción o botón electo:

*****************************

En la primera interfaz se coloca una imagen de fondo, con el logo en la parte central. En la parte superior se añaden tres botones:

* El primero es para iniciar sesión de parte del comensal.
* El segundo para explorar los establecimientos disponibles sin necesidad de registrarse o iniciar sesión.
* El tercer botón es para iniciar sesión como establecimiento.

Finalmente, en la parte inferior se encuentran las redes sociales de 

****************************

En la segunda ventana se muestra el formulario para inicio de sesión donde se solicitan los datos del comensal con el que se registró: el número de teléfono y la contraseña. Al dar click en el botón de ingresar, se validan los datos desde javascript y se muestra un mensaje en caso de no cumplir con los requisitos. La otra opción es registrarse.

Se conserva la imagen de fondo, el logo lateral y el pie de la página con datos sobre la plataforma.

********************************

En la tercera ventana se muestra el formulario para registro de un usuario o comensal donde se solicitan los datos del comensal con el que se registrará: el nombre, contraseña, teléfono, ubicación. Al dar click en el botón de ubicar, se obtienen los datos en coordenadas (latitud y longitud) para almacenarlo. Al seleccionar el botón “Registrar” se mandan los datos a la base de datos para su inserción. Se conserva la imagen de fondo, el logo lateral y el pie de la página con datos sobre la plataforma.

******************************************

## **USO DEL MODELO VISTA CONTROLADOR**

Es un estilo de arquitectura de software que separa los datos de una aplicación, la interfaz de usuario, y la lógica de control en tres componentes distintos. Se trata de un modelo muy maduro y que ha demostrado su validez a lo largo de los años en todo tipo de aplicaciones, y sobre multitud de lenguajes y plataformas de desarrollo.

* El Modelo que contiene una representación de los datos que maneja el sistema, su lógica de negocio, y sus mecanismos de persistencia.
* La Vista, o interfaz de usuario, que compone la información que se envía al cliente y los mecanismos interacción con éste.
* El Controlador, que actúa como intermediario entre el Modelo y la Vista, gestionando el flujo de información entre ellos y las transformaciones para adaptar los datos a las necesidades de cada uno.

En este proyecto lo creamos como se muestra a continuación, creando para cada vista su respectivo controlador, ordenando los directorios para hacerlo comprensible, se explican en términos generales algunos archivos empleados:

***************************************************


### **7. SPRINT REVIEW (SPRINT 3)**

El Sprint Review es uno de los cinco eventos de Scrum, y ocurre en el final del Sprint, para inspeccionar el incremento y adaptar el Product Backlog en caso de que sea necesario. Es una gran oportunidad para poder recibir feedback sobre el desarrollo del producto.

* El Product Owner se encargó de organizar e invitar a la reunión a todo el equipo Scrum.
* El Product Owner explicó qué items del Product Backlog han sido finalizados, y cuáles no.
* El equipo de desarrollo se encargó de hacer la demostración del incremento terminado durante el Sprint.
* El Product Owner comentó sobre el estado del Product Backlog, ya que se incluyeron las historias de uso.
* Se realizó una review del proyecto, y se decidió qué es lo siguiente que se haría. En base a esto, el Product Owner se encargó de reorganizar el 
* Product Backlog, añadiendo las actividades culminadas y los comentarios pertinentes.
* Se hizo una review sobre tiempos, presupuesto y alcance del proyecto para futuros Sprints.

## **PRUEBAS DE FUNCIONAMIENTO**

************************


## **RESULTADOS Y CONCLUSIÓN**


Al final del Sprint lograron cumplirse los objetivos, donde cada integrante del equipo se encargó de cierta tarea en específico y tal como lo previsto, se ocuparon recursos previos como requisitos funcionales y no funcionales, para generar las historias de uso y así poder establecer una pila de trabajo, se implementó, además, el modelo vista controlador para la correcta separación del código en tres capas diferentes, acotadas por su responsabilidad, en lo que se llaman Modelos, Vistas y Controladores. Lo anterior mejoró la administración de cambios y volvió más dinámico al código. El login se creó con éxito para cada uno de nuestros clientes objetivos; el establecimiento, por una parte, y el comensal por otra, dejando abierta la posibilidad de entrar a la página sin previo registro solo para explorar las opciones de forma rápida. Se respetaron la paleta de colores y diseño aprobado por el cliente con anterioridad. Se cumplió también el objetivo de diseñar el frontend, ya que éste consistió en la conversión de datos en una interfaz gráfica para que el usuario pueda ver e interactuar con la información de forma digital usando HTML, CSS y JavaScript.
Se empleó de forma eficiente la metodología SCRUM, ya que las actividades se asignaron a cada integrante con base en su rol, se fueron calculando los tiempos y herramientas necesarias a través de los sprints y lograron resolverse algunos inconvenientes.






















