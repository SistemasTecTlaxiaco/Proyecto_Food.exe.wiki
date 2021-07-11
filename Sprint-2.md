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
La tabla principal que alberga estos datos es la tabla “establecimiento”, la cual, almacenada el id del establecimiento, el nombre, el teléfono, la contraseña, el doc_valida, el horario y el usuario. Para el campo id_establecimiento se estableció el tipo de dato int, y los campos restantes son de tipo String. Como llave primaria 
se definió el campo id_establecimiento.</br>

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/MOCKUPS%20RESULTANTES%20SPRINT%201.png)

La segunda tabla que interactúa con los datos del comensal es la tabla “compra”. Aquí se alberga de manera general los datos relacionados con las compras realizadas, y para ello, se requiere de los datos del cliente. Esta tabla emplea cuatro campos: id_compra, id_cliente, id_establecimiento y id_pedido. Es importante mencionar que esta tabla únicamente acepta datos de tipo entero. El campo id_compra está definido como llave primaria de la tabla, los campos restantes, tomando en cuenta el campo id_cliente son llaves foráneas.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/MOCKUPS%20RESULTANTES%20SPRINT%201%202.png)

La tabla “cuenta_con”, al igual que la anterior almacena los datos del comensal. Esta tabla contiene cuatro campos: id_cuenta, id_red, id_cliente y fecha_acc. Los tres primeros campos admiten datos de tipo numérico, mientras que el campo date almacena datos de tipo date. El campo id_cuenta está definido como llave primaria de la tabla, y los campos id_cliente y id_red son llaves foráneas, permitiendo concatenar los datos de tablas externas.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/MOCKUPS%20RESULTANTES%20SPRINT%201%203.png)

***
#CODIFICACIÓN	<br />
Para poder codificar el archivo que permita insertar un nuevo establecimiento a la base de datos se utilizó la herramienta Visual Studio Code. Aquí se declaran las variables que almacenaran los datos del registro, tales como usuario, contraseña, teléfono y archivo. Se define el método de arranque y se incluye la línea de código que permite realizar la conexión con la base de datos. Si los datos registrados son incorrectos, se muestra un error y se carga la página de registro, de lo contrario, de haberse realizado exitosamente el registro se redireccionará al establecimiento de manera automática a la página de inicio del establecimiento.<br>

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/NewCODIFICACI%C3%93N.png)

Para validar que el establecimiento ya se encuentre registrado en la base de datos se emplea el siguiente código, en donde se utiliza el usuario y contraseña para comprobar el registro en la base de datos. Se vuelve a invocar la conexión con la base de datos. Posteriormente se realiza una consulta tomando en cuenta los parámetros de usuario y contraseña para saber si los datos se encuentran en la tabla correspondiente. Si existen coincidencias con los datos almacenados, se redirigirá al establecimiento a su perfil correspondiente, de lo contrario se retornará a la página de inicio, mostrando a su vez un error en donde se especifica que el establecimiento no se encuentra registrado.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/NewCODIFICACI%C3%93N%202.jpg)

*** 
#PRUEBAS DEL FUNCIONAMIENTO <br />
Para corroborar que lo anterior funcione correctamente, es necesario cargar la ventana de registro del establecimiento. Ingresamos los datos correspondientes y presionamos sobre el botón “Registrar”. Posteriormente, se muestra un mensaje en pantalla indicando que los datos son correctos y fueron registrados en la base de datos.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/PRUEBAS%20DE%20FUNCIONAMIENTO.jpg)

Cargamos la base de datos, y nos dirigimos a la tabla “establecimiento”, ya que esta es la que almacena los datos de registro del establecimiento. Como se observa en la siguiente ilustración, el registro del establecimiento se realizó de manera exitosa.

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/PRUEBAS%20DE%20FUNCIONAMIENTO%202.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/PRUEBAS%20DE%20FUNCIONAMIENTO%203.jpg)

# SPRINT PLANNING (SPRINT 2)  <br />
Para la siguiente reunión se volvió a rellenar el formato para llevar un registro del sprint. Se definió el objetivo o meta del encuentro. <br />
Es importante mencionar que la reunión para planear este Sprint se realizó mediante la plataforma de Microsoft Temas. <br />

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/SPRINT%20PLANNING%20(SPRINT%202).png)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/SPRINT%20PLANNING%20(SPRINT%201)%202.jpg)
***
# SPRINT BACKLOG (SPRINT 2) <br />
La nueva historia sobre la que se trabajó fue la 3B encargada de la configuración del establecimiento, se desglosaron las tareas relacionadas y se designó al responsable por actividad. <br />
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/SPRINT%20REVIEW%20(SPRINT%202)%203.jpg)

***
# MOCKUPS RESULTANTES DEL SPRINT 2 <br />
Git es un software de control de versiones gratis y de código abierto. Fue creado por Linus Torvalds en 2005. Esta herramienta es un sistema de control de versiones que fue inicialmente desarrollado para trabajar con varios desarrolladores en el núcleo de Linux.
Además, los requerimientos en este tipo de proyectos cambian constantemente. Así que un sistema de control de versiones permite a los desarrolladores revertir y regresar a una versión anterior de su código.
El sistema de ramas en Git permite a los desarrolladores trabajar individualmente en una tarea (Por ejemplo: una rama -> una tarea O una Rama -> un desarrollador). Básicamente, se puede pensar en Git como una aplicación de software pequeña que controla tu código base, si eres un desarrollador.
Si queremos empezar a usar Git, necesitamos saber dónde alojar nuestros repositorios.
Un repositorio (o "Repo" para abreviar) es un proyecto que contiene múltiples archivos. En nuestro caso un repositorio contendrá archivos basados en código. Hay dos maneras en que se pueden alojar los repositorios. Uno es en línea (en la nube) y la segunda es fuera de línea (auto-instalado en tu servidor).
Hay tres servicios de alojamiento popular de Git: GitHub (propiedad de Microsoft), GitLab (propiedad de GitLab) y BitBucket. Usaremos GitHub como nuestro servicio de alojamiento.
Antes de usar Git debemos saber por qué lo necesitamos.
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/GIT%20CON%20INCIDENCIAS.jpg)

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
* Git init
Comando que se utiliza una sola vez durante la configuración inicial de un repositorio nuevo. Al ejecutar este comando, se creará un nuevo subdirectorio. git en tu directorio de trabajo actual.
* Git branch
Las ramas (branch) son altamente importantes en el mundo de Git. Usando ramas, varios desarrolladores pueden trabajar en paralelo en el mismo proyecto simultáneamente. Podemos usar el comando git branch para crearlas, listarlas y eliminarlas.
Creando una nueva rama: git branch <nombre-de-la-rama>
* Git status
El comando de git status nos da toda la información necesaria sobre la rama actual. Podemos encontrar información como:
* Si la rama actual está actualizada
* Si hay algo para confirmar, enviar o recibir (pull).
* Si hay archivos en preparación (staged), sin preparación(unstaged) o que no están recibiendo seguimiento (untracked)
* Si hay archivos creados, modificados o eliminados
* Git add
Cuando creamos, modificamos o eliminamos un archivo, estos cambios suceden en local y no se incluirán en el siguiente commit (a menos que cambiemos la configuración).
Necesitamos usar el comando git add para incluir los cambios del o de los archivos en tu siguiente commit.
•	Añadir un único archivo: git add <archivo>
•	Añadir todo de una vez: git add.
* Git commit
Este sea quizás el comando más utilizado de Git. Una vez que se llega a cierto punto en el desarrollo, queremos guardar nuestros cambios (quizás después de una tarea o asunto específico).
Git commit es como establecer un punto de control en el proceso de desarrollo al cual puedes volver más tarde si es necesario.
También necesitamos escribir un mensaje corto para explicar qué hemos desarrollado o modificado en el código fuente. git commit -m "mensaje de confirmación"
* Git push
Después de haber confirmado tus cambios, el siguiente paso que quieres dar es enviar tus cambios al servidor remoto. Git push envía tus commits al repositorio remoto.
 
git push <nombre-remoto> <nombre-de-tu-rama>
De todas formas, si tu rama ha sido creada recientemente, puede que tengas que cargar y subir tu rama con el siguiente comando: git push --set-upstream <nombre- remoto> <nombre-de-tu-rama>

***
# Presentación y validación del prototipo en una o varias reuniones hasta confirmar la funcionalidad que necesita el cliente <br />
Para poder validar la funcionalidad del prototipo y comenzar con las siguientes fases del sistema, fue necesario realizar una reunión con el cliente y así, determinar si el sistema satisface las necesidades del cliente o usuario final. Dicha reunión se realizó mediante la plataforma Microsoft Teams y en conjunto con los integrantes del equipo y de la presencia del cliente se valoró el login diseñado.
***
# CONCLUSIÓN Y RESULTADOS <br />
El back end del sitio web consiste en un servidor, una aplicación y una base de datos. Se toman los datos, se procesa la información y se envía al usuario. Lo que hará que funcione correctamente esto se realizara n conjunto con el front end. El back end contiene la lógica de la aplicación que maneja los datos ya que es el que está de lado del servidor.
El Back-End hace cosas que el usuario no ve a simple vista pero que son necesarias para que el sitio funcione de manera correcta, programa las funciones que tendrá el sitio, maneja las bases de datos, la optimización de recursos, vigila la seguridad del sitio, entre otras funciones.
Estos servicios ofrecen grandes ventajas como seguridad, facilidad de integración y funcionalidades preestablecidas. Pero hay que tener en cuenta que es un servicio y cómo todo servicio hay que pagar.
Es importante, que el login nos permite llevar el control del acceso al sistema mediante la identificación del usuario. El usuario puede hacer un login para tener acceso a la información del sistema y a sus diversas funcionalidades. De esta forma se puede autenticar al usuario y establecer un entorno inicial para el usuario.
Por otra parte, la encriptación de los datos nos es útil ya que cifra la información que nos ayuda a que la información sea más segura. También existen algunos algoritmos de cifrado que pueden proporcionar un mecanismo para verificar la identidad de la persona que envía el mensaje. Además, existen algunos métodos de cifrado que pueden ayudar a documentos vinculados o transacciones con personal específico o sistemas de gestión. Pero, en general, se utiliza con mayor frecuencia para proteger las comunicaciones.


