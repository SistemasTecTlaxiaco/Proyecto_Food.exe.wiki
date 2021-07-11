# ÍNDICE
<br />
* LISTA DE ILUSTRACIONES <br/>
* PARTICIPANTES EN EL PROYECTO	<br />
* OBJETIVO <br/>
* DESCRIPCIÓN <br />
* DISEÑO DE BASE DE DATOS<br />
* PRODUCT BACKLOG<br />
* SPRINT PLANNING <br />
* SPRINT BLACKLOG <br />
* MOCKUPS <br />
* CODIFICACIÓN	<br />
* PRUEBAS DEL FUNCIONAMIENTO <br />
* SPRINT PLANNING (SPRINT 2)  <br />
* SPRINT BACKLOG (SPRINT 2) <br />
* MOCKUPS RESULTANTES DEL SPRINT 2 <br />
* Descargar e instalación de GIT <br />
* Alojamiento del repositorio <br />
* Código GIT utilizado  <br />
* Presentación y validación del prototipo en una o varias reuniones hasta confirmar la funcionalidad que necesita el cliente <br />
* CONCLUSIÓN Y RESULTADOS <br />
***
#LISTA DE ILUSTRACIONES
<br/>
* Ilustración 1 Panel de control Xampp <br/>
* Ilustración 2 Página principal phpMyAdmin <br/>
* Ilustración 3 Estructura de base de datos<br/>
* Ilustración 4 Estructura tabla agrega <br/>
* Ilustración 5 Estructura tabla cliente <br/>
* Ilustración 6 Estructura tabla compra <br/>
* Ilustración 7 Estructura tabla contiene <br/>
* Ilustración 8 Estructura tabla cuenta_con <br/>
* Ilustración 9 Estructura tabla detalle_pedido <br/>
* Ilustración 10 Estructura tabla establecimiento <br/>
* Ilustración 11 Estructura tabla menú <br/>
* Ilustración 12 Estructura tabla oferta <br/>
* Ilustración 13 Estructura tabla pago <br/>
* Ilustración 14 Estructura tabla pedido <br/>
* Ilustración 15 Estructura tabla platillos <br/>
* Ilustración 16 Estructura tabla red_social <br/>
* Ilustración 17 Estructura tabla tipo_menu <br/>
* Ilustración 18 Estructura tabla ubicación <br/>
* Ilustración 19 Product Backlog <br/>
* Ilustración 20 Sprint <br/> 
* Ilustración 21 Reunión Sprint Planning <br/>
* Ilustración 22 Sprint Backlog <br/>
* Ilustración 23 Tabla cliente <br/>
* Ilustración 24 Tabla compra <br/>
* Ilustración 25 Tabla cuenta_con <br/>
* Ilustración 26 Ventana ingresarCliente <br/>
* Ilustración 27 Prueba de funcionamiento login <br/>
* Ilustración 28 Prueba de funcionamiento base de datos <br/>
* Ilustración 29 Tabla establecimiento <br/>
* Ilustración 30 Tabla compra <br/>
* Ilustración 31 Tabla contiene <br/>
* Ilustración 32 Validación cliente <br/>
* Ilustración 33 Validación general <br/>
* Ilustración 34 Prueba de funcionamiento login <br/>
* Ilustración 35 Prueba de funcionamiento base de datos <br/>
* Ilustración 36 Product Backlog <br/>
* Ilustración 37 Sprint 6 <br/>
* Ilustración 38 Reunión Sprint Planning (Sprint 2) <br/>
* Ilustración 39 Sprint Backlog (Sprint 2) <br/>
* Ilustración 40 Estructura GIT<br/>
* Ilustración 41 Descargar e instalación de GIT <br/>
* Ilustración 42 Alojamiento del repositorio <br/>

***
# PARTICIPANTES EN EL PROYECTO

| Rol | Nombre del integrante |
| ------------- | ------------- |
| Líder del proyecto  | Nancy Velasco Santiago  |
| Programador  | Dulce Belem Mendoza Acuña  |
| Analista  | Dulce Belem Mendoza Acuña  |
| Diseñador  | Nancy Velasco Santiago  |
| Diseñador de base de datos  | Jeser Leonel Peña Nieto  |
| Tester  | Brenda López Pérez  |

***
# OBJETIVO <br />
Diseñar una base de datos con el mockup mejorado, aplicando metodología scrum y validando con el cliente.

***
#DESCRIPCIÓN <br/>
En esta práctica se diseñó la base de datos que se utilizara para el almacenamiento de los datos que el cliente requiera. Así como la seguridad de la app y sesiones 
en php. Se utilizaron GitHub y Heroku para realizar una configuración de ambiente remoto y validar con el cliente.
Para el buen funcionamiento y mejorar el diseño de la app se realizaron videollamadas aplicando la metodología scrum tanto entre los integrantes del equipo como 
con él cliente.

***
#DISEÑO DE BASE DE DATOS<br />
Para poder crear la base de datos, fue necesario utilizar las herramientas de gestión de bases de datos que Xampp ofrece, tal es el caso de MySQL.<br/>
Antes de comenzar es necesario iniciar los servicios de Apache y MySQL para poder tener acceso a las diversas herramientas que el servidor independiente Xampp nos ofrece.<br/>

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db.jpg)

A continuación, se muestran las tablas contenidas en la base de datos empleada. Cada tabla cumple con una función específica dentro del sistema.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db2.jpg)

La estructura de las tablas es simple, se tiene el nombre de la tabla con sus campos correspondientes, así como el tipo de dato que estos admiten. Esto fue definido en prácticas anteriores, con la finalidad de evitar inconsistencia de datos almacenados en la base de datos. También, en las ilustraciones que se muestran a continuación se observan las llaves primarias y foráneas de cada tabla, junto a las columnas que albergan este campo, con su respectiva cardinalidad.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db3.jpg)

En esta tabla se registran todos los datos del cliente, para que de esta forma pueda tener acceso a la información del establecimiento

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db4.jpg)

Aquí se registrarán los datos pertenecientes a las compras realizadas por los clientes.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db5.jpg)

En esta	parte	se almacenan datos relacionados al establecimiento.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db6.jpg)

Aquí se almacenan los datos referentes a la cuenta.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db7.jpg)

En esta parte se almacenarán los detalles del pedido.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db8.jpg)

En esta ventana se almacenan todos los datos necesarios del establecimiento para que el cliente tenga más conocimientos sobre ellos, como, por ejemplo, el horario de trabajo.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db9.jpg)

Aquí se almacenarán los datos referentes a el menú del establecimiento.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db10.jpg)

En esta parte se almacenarán los datos referentes a las ofertas que ofrece el establecimiento.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db11.jpg)

En esta tabla se almacenarán los datos con referencia al pago del pedido.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db12.jpg)

En esta tabla se almacenarán los datos referentes al pedido.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db13.jpg)

En esta tabla se almacenarán los datos referentes a las redes sociales.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db14.jpg)

Estructura tabla platillos.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db15.jpg)

Estructura tabla tipo_menu.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db16.jpg)

En esta tabla se almacenarán los datos referentes a la ubicación del establecimiento.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db17.jpg)


![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Db18.jpg)


***
#PRODUCT BACKLOG <br/>
El Product Backlog o pila de producto en un proyecto que sigue la metodología Scrum consiste en una lista con todos los requerimientos iniciales del producto que 
se va a desarrollar. Se trata de una lista dinámica, que irá evolucionando a medida que lo hace el producto y el entorno del proyecto. La finalidad de crear esta lista 
no es otra que identificar las necesidades del producto para lograr su máxima utilidad. Esta lista de Product Backlog contiene la descripción de las tareas y subtareas 
que se van a realizar para la ejecución de cada requisito. Tareas que se organizarán en función de sus prioridades. Además, la pila de producto también indica una 
estimación del tiempo en la que cada tarea se va a desarrollar y el valor que cada una le da al producto.
A partir de las historias de uso, se generó el producto backlog, del que nos basaremos para ir retomando las actividades en los sprints. Aquí se listan por prioridad 
para generar la pila de pendientes según ese criterio. <br/>
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/PRODUCT%20BACKLOG.png)

***

#SPRINT PLANNING <br />
Al inicio de cada Sprint se realiza una reunión en donde participan todos los integrantes del equipo Scrum para debatir puntos importantes del Sprint Planning. Aquí 
se inspecciona el producto backlog, seleccionando a su vez los productos backlog Ítems con los que se va a trabajar durante el tiempo que dure el Sprint. 
Para esta ocasión, en el sprint 5 se describe el sprint goal, sprint backlog y atributos relacionados retomando para este sprint las historias de uso 11A y 3B, 
desglosando las actividades que conlleva su realización.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/SPRINT%20PLANNING%20(SPRINT%201).png)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/SPRINT%20PLANNING%20(SPRINT%201)%202.png)

***
#SPRINT BLACKLOG <br />
En este apartado, se definio la manera en la que se realizaran las actividades planteadas para poder cumplir con el sprint goal. Se comienza definiendo las tareas, 
asignando a su vez el estado de cada una de estas, también se establece el integrante responsable de cada actividad y la sección a la que pertenece.</br>

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/SPRINT%20BACKLOG%20(SPRINT%201).png)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/SPRINT%20BACKLOG%20(SPRINT%202).png)

***
#MOCKUPS <br />
Para poder cumplir con todas las actividades definidas para este sprint, se crearon las tablas para almacenar los datos del establecimiento. 
La tabla principal que alberga estos datos es la tabla “establecimiento”, la cual, almacenada el id del establecimiento, el nombre, el teléfono, la contraseña, el 
doc_valida, el horario y el usuario. Para el campo id_establecimiento se estableció el tipo de dato int, y los campos restantes son de tipo String. Como llave primaria 
se definió el campo id_establecimiento.</br>

***
#CODIFICACIÓN	<br />
Para poder codificar el archivo que permita insertar un nuevo establecimiento a la base de datos se utilizó la herramienta Visual Studio Code. Aquí se declaran las variables que almacenaran los datos del registro, tales como usuario, contraseña, teléfono y archivo. Se define el método de arranque y se incluye la línea de código que permite realizar la conexión con la base de datos. Si los datos registrados son incorrectos, se muestra un error y se carga la página de registro, de lo contrario, de haberse realizado exitosamente el registro se redireccionará al establecimiento de manera automática a la página de inicio del establecimiento.<br>

*** 
#PRUEBAS DEL FUNCIONAMIENTO <br />
Para corroborar que lo anterior funcione correctamente, es necesario cargar la ventana de registro del establecimiento. Ingresamos los datos correspondientes y presionamos sobre el botón “Registrar”. Posteriormente, se muestra un mensaje en pantalla indicando que los datos son correctos y fueron registrados en la base de datos.

# SPRINT PLANNING (SPRINT 2)  <br />
Para la siguiente reunión se volvió a rellenar el formato para llevar un registro del sprint. Se definió el objetivo o meta del encuentro. <br />
Es importante mencionar que la reunión para planear este Sprint se realizó mediante la plataforma de Microsoft Temas. <br />
![]()
***
# SPRINT BACKLOG (SPRINT 2) <br />
La nueva historia sobre la que se trabajó fue la 3B encargada de la configuración del establecimiento, se desglosaron las tareas relacionadas y se designó al responsable por actividad. <br />
![]()

***
# MOCKUPS RESULTANTES DEL SPRINT 2 <br />
Git es un software de control de versiones gratis y de código abierto. Fue creado por Linus Torvalds en 2005. Esta herramienta es un sistema de control de versiones que fue inicialmente desarrollado para trabajar con varios desarrolladores en el núcleo de Linux.
Además, los requerimientos en este tipo de proyectos cambian constantemente. Así que un sistema de control de versiones permite a los desarrolladores revertir y regresar a una versión anterior de su código.
El sistema de ramas en Git permite a los desarrolladores trabajar individualmente en una tarea (Por ejemplo: una rama -> una tarea O una Rama -> un desarrollador). Básicamente, se puede pensar en Git como una aplicación de software pequeña que controla tu código base, si eres un desarrollador.
Si queremos empezar a usar Git, necesitamos saber dónde alojar nuestros repositorios.
Un repositorio (o "Repo" para abreviar) es un proyecto que contiene múltiples archivos. En nuestro caso un repositorio contendrá archivos basados en código. Hay dos maneras en que se pueden alojar los repositorios. Uno es en línea (en la nube) y la segunda es fuera de línea (auto-instalado en tu servidor).
Hay tres servicios de alojamiento popular de Git: GitHub (propiedad de Microsoft), GitLab (propiedad de GitLab) y BitBucket. Usaremos GitHub como nuestro servicio de alojamiento.
Antes de usar Git debemos saber por qué lo necesitamos.
![]()

***
# Descargar e instalación de GIT <br />
Debido a que el Command Prompt (o consola de Windows) no es muy amigable y no soporta comandos de Unix, la web de Git nos proporciona una herramienta muy buena llamada Git Bash y que nos permitirá escribir comandos como si estuviésemos en Linux o Mac OS X.
Para empezar, entra a la página de Git, darle click al botón de Downloads for Windows.

Una vez descargada, dale click al archivo con el formato Git- version.exe. Al inicio preguntará por permisos para ejecutar el instalador, a lo cual debemos responder que sí, seleccionaremos only show new options para una instalación rápida.

Al finalizar la instalación, nos dará la opción de abrir Git Bash para finalizar y ésta será la terminal que usaremos para ingresar comandos Unix y de Git sobre todo

***
# Alojamiento del repositorio <br />
En esta ocasión trabajaremos en el proyecto localmente y después crear el repositorio en GitHub y enviarlo a remate esto permite hacer un nuevo repositorio de un folder existente en nuestra computadora y enviarlo a GitHub. El proyecto se encuentra en nuestra computadora y lo convertiremos en un repositorio en GitHub.
***
# Código GIT utilizado  <br />
***
# Presentación y validación del prototipo en una o varias reuniones hasta confirmar la funcionalidad que necesita el cliente <br />
***
# CONCLUSIÓN Y RESULTADOS <br />

