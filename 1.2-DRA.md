![Portadainicial](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/41a5b6e13056b6ac7aba21591732f3facbe8cae8/PORTADA%20ARQUITECTURA.png)

***
# ÍNDICE
<br />
* INTRODUCCIÓN	<br />
* PARTICIPANTES EN EL PROYECTO	<br />
* ALCANCE DE LA ARQUITECTURA	<br />
* OBJETIVOS DE LA ARQUITECTURA	<br />
* RESTRICCIONES DE ARQUITECTURA	<br />
* MOCKUPS: Vista general inicial	<br />
* Vista del cliente (comensal)	<br />
* Vista del cliente (Establecimiento)	<br />
* DIAGRAMA DE CLASES	<br />
* DIAGRAMA DE SECUENCIA	<br />
* VISTA DE DATOS	<br />
* DIAGRAMA DE COMPONENTES	<br />
* DIAGRAMA DE ESTADOS	<br />
* DIAGRAMA DE DESPLIEGUE	<br />
* MODELO VISTA CONTROLADOR	<br />
* CONCLUSIONES	<br />
* BIBLIOGRAFÍA	<br />

***

# LISTA DE FIGURAS
<br />
* Ilustración 1 Participantes en el proyecto <br />
* Ilustración 2 Objetivos de la arquitectura <br />
* Ilustración 3 Restricciones de arquitectura <br />
* Ilustración 4 Vista general inicial <br />
* Ilustración 5 Vista del cliente (comensal) explorar <br />
* Ilustración 6 Vista del cliente (comensal) II <br />
* Ilustración 7 Vista del cliente (comensal) ofertas <br />
* Ilustración 8 Vista del cliente (comensal) datos generales <br />
* Ilustración 9 Vista del cliente (comensal) menú <br />
* Ilustración 10 Vista del cliente (comensal) acompañamientos <br />
* Ilustración 11 Vista del cliente (comensal) menú <br />
* Ilustración 12 Vista del cliente (comensal) bebidas <br />
* Ilustración 13 Vista del cliente (comensal) pedido <br />
* Ilustración 14 Vista del cliente (comensal) pedido en camino <br />
* Ilustración 15 Vista del cliente (comensal) XI <br />
* Ilustración 16 Vista del cliente (comensal) estatus del pedido <br />
* Ilustración 17 Vista del cliente (comensal) cuenta total y forma de pago <br />
* Ilustración 18 Vista del cliente (comensal) ofertas <br />
* Ilustración 19 Vista del cliente (comensal) agregar ofertas <br />
* Ilustración 20 Vista del cliente (comensal) redes sociales <br />
* Ilustración 21 Vista del cliente (comensal) compartir <br />
* Ilustración 22 Vista del cliente (comensal) gracias pro compartir <br />
* Ilustración 23 Vista del cliente (comensal) mesas <br />
* Ilustración 24 Vista del cliente (comensal) mesas disponibles <br />
* Ilustración 25 Vista del cliente (Establecimiento) registro <br />
* Ilustración 26 Vista del cliente (Establecimiento) registro exitoso <br />
* Ilustración 27 Vista del cliente (Establecimiento) datos generales del establecimiento <br />
* Ilustración 28 Vista del cliente (Establecimiento) actualización menú <br />
* Ilustración 29 Vista del cliente (Establecimiento) actualización ofertas <br />
* Ilustración 30 Vista del cliente (Establecimiento) redes disponibles <br />
* Ilustración 31 Vista del cliente (Establecimiento) lista de pedidos <br />
* Ilustración 32 Vistas generales del prototipo <br />
* Ilustración 33 Diagrama de clases <br />
* Ilustración 34 Diagrama de secuencia cliente I <br />
* Ilustración 35 Diagrama de secuencia cliente II <br />
* Ilustración 36 Diagrama de secuencia administrador de establecimiento <br />
* Ilustración 37 Vista de datos <br />
* Ilustración 38 Diagrama de componentes <br />
* Ilustración 39 Diagrama de estados cliente <br />
* Ilustración 40 Diagrama de estados establecimientos <br />
* Ilustración 41 Diagrama de despliegue <br />
* Ilustración 42 Modelo vista cotnrolador <br />
* Ilustración 43 Resultados <br />

***


# INTRODUCCIÓN
<br />
A través de este documento se pretende informar sobre todos los aspectos generales de la plataforma desde el punto de vista de la arquitectura, teniendo como base el modelo Vista controlador, y permitiendo ver los alcances, factores y aspectos a mejorar y trabajar para poner en marcha el sistema. Se consideran todos los requisitos, mockups, y objetivos establecidos hasta la fecha, validando cada aspecto con el cliente para mejorar según las necesidades. También es importante mencionar que cada integrante cumplió con el rol designado, contribuyendo a establecer una estructura sólida del proyecyo.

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
# ALCANCE DE LA ARQUITECTURA<br />
La mayor parte de la estructura está basada en los requisitos funcionales y no funcionales, haciendo énfasis en las necesidades del cliente, sin embargo, se pretende crear el sistema de forma realista conservando los factores que resaltan el valor agregado, para no afectar el rendimiento y pueda ser utilizado por las dos partes del cliente objetivo, ya que si bien , por una parte deben usarlo los comensales de forma ocasional, resulta atractivo que no sea una aplicación instalable, sino que es flexible y compatible con varios navegadores para poder acceder sin mayores requisitos del sistema anfitrión, requiriendo solo permisos de la ubicación y el autocompletado de usuario y contraseña para redes sociales, logrando que así el cliente/comensal aproveche al máximo las herramientas de la plataforma. <br />
Por otro lado, se cuida que los establecimientos puedan usarlo de forma que se registren con los datos del establecimiento (nombre, ubicación, teléfono de contacto) y generando un usuario y contraseña para administrar su información, pudiendo así modificar las diversas características (promociones pagadas, ofertas cercanas al usuario, menús) para dar difusión a su negocio.  <br />
Por ello, el sistema será implementado en la web, sin objetivos de adaptarlo a una versión móvil, ya que le quitaría flexibilidad y rendimiento, teniendo como primer paso tras levantar los requerimientos, el diseño de los mockups para verificar y modificar elementos que el cliente requiera durante las reuniones, para ello, también se van añadiendo o modificando los objetivos y requerimientos de arquitectura buscando que satisfagan la disponibilidad, usabilidad, escabilidad, modificalidad y demás características ideales para un sistema.


***

# OBJETIVOS DE LA ARQUITECTURA

| Objetivos| Descripción |
| ------------- | ------------- |
| Modificabilidad  | Al ser un atributo de calidad, estamos comprometidos con que el costo por los cambios a realizar sea mínimo, para ello, tenemos documentado y esquematizada cada sección del sistema, haciendo posible que la plataforma se adapte a los cambios futuros. <br />También, la arquitectura debe soportar la migración entre sistemas gestores y sistemas de creación en caso de modificaciones. |
| Interoperabilidad | Al usar la plataforma, ésta tendrá la capacidad de intercambiar datos e información con otros sistemas, como es el caso de las redes sociales, ya que hace uso de los inicios de sesión en dichas aplicaciones, compartiendo publicaciones, y en algunos casos, debe intercambiar datos al ingresar tarjetas de crédito como forma de pago (sin embargo, es una característica que aún está por aprobarse e implementarse). |
| Seguridad | Todas las comunicaciones deben ser autenticadas y encriptadas usando certificados y claves cifradas. <br />Por manejar contraseñas de otras redes sociales, se tiene especial cuidado con no alojar dicha información en el servidor, sino solo ocuparlo cuando es necesario. Lo mismo con los datos de las tarjetas de crédito, borrando los datos del cliente una vez abandona el establecimiento (acción reconocida al pagar o desocupar la mesa).<br /> Por parte del establecimiento, el sistema implementa la seguridad al verificar la existencia del establecimiento y evitar la duplicación (revisando las ubicaciones, asignando un identificador único al registrarse).  |
| Portabilidad | La plataforma, estará diseñada con PHP, el servidor hará uso de MYSQL y aún está en progreso el establecimiento de demás lenguajes y herramientas, ya que se busca flexibilidad, que funcione en todo sistema operativo y navegador, teniendo priorizado los más usados (Chrome, Safari, Firefox) lo que lo transforma en un sistema portátil con capacidad de adaptarse a la vista de un ordenador o un móvil.  |
| Mantenible  | Cumple con la función y objetivos iniciales, además tiene la capacidad de evolucionar según las necesidades surgentes de los clientes y tiempos.  |
| Confiabilidad | No maneja datos personales de impacto, no causa daños físicos en caso de fallos por parte del sistema en el lado del cliente comensal. Por otra parte, se tiene sumo cuidado con los datos del establecimiento, en caso de fallos se espera contar con una copia de seguridad con los datos referente a estado de pedidos, ventas y promociones.   |
| Eficiencia | La plataforma no desperdicia recursos del sistema, ya que no requiere actualizaciones constantes, siendo el único escenario donde se puede saturar, cuando el establecimiento no satisface la demanda de pedidos.  |
| Expansibilidad | Se pueden desarrollar versiones posteriores para realizar cambios y complementar con los requerimientos de las generaciones actuales, pero no se tienen objetivos de adaptarlo a versión de aplicación móvil, ya que considera innecesario.  |
| Predictibilidad | El proyecto fue dividido desde un principio en distintas fases, de forma simplificada retomando: requisitos, diseño y construcción, siendo que cada fase se respeta y no se comienza con una nueva sin culminar la anterior, sin embargo, a diferencia de lo convencional con esta técnica, si se retoman o anexan puntos a fases anteriores y se mejora con ello, sin limitarse a “una única vez” por fase. |
| Escabilidad | La plataforma debe ser capaz de soportar a mas de 1000 usuarios sin perder la eficiencia y flexibilidad en el acceso.  |


***
# RESTRICCIONES DE ARQUITECTURA
<br /> Las restricciones imponen condiciones sobre la arquitectura que normalmente no son negociables, y en el caso de nuestro sistema, no es la excepción. <br/>
| Clasificación | DESCRIPCIÓN CON RNF ASOCIADO |
| ------------- | ------------- |
| Desarrollo | La primera versión del producto debe estar disponible antes del mes de Junio del año 2021. |
| Negocios | Para que el proyecto tenga impacto y sea funcional, debe contarse con el apoyo del cliente, por lo que el equipo necesita estar en constante comunicación haciendo reuniones para mostrar avances y posibles cambios o contribuciones. |
| Rendimiento | RNF-01 Tiempo de respuesta <br /> Realizar toda funcionalidad de la plataforma y transacciones, respondiendo en menos de 5 segundos <br /> RNF-02 Eficiencia <br /> Operar adecuadamente con más de 1000 clientes simultáneos en diferentes establecimientos. <br /> RNF-03 Actualización <br /> Modificar información en la base de datos y reflejar cambios en menos de 5 segundos |
| Requerimientos físicos | RNF-09 Portabilidad <br /> No requiere de otros sistemas al ser una plataforma, pero depende del acceso a internet. Utilizar sin instalar ningún software, además de un navegador web. <br /> Compatible con los navegadores web: Chrome, Firefox, Internet Explorer. <br /> RNF-10 Entorno <br /> Requiere acceso a un celular, tableta o dispositivo con escáner de código de barras. |
|  Soporte | El sistema mostrará su interfaz en idioma español por ahora. <br /> El sistema debe trabajar sobre cualquier navegador con soporte para el protocolo http versión 1.1 y posteriores. |
| Aspectos generales | A cada usuario por parte del registro de un establecimiento, se le asigna un login y clave del sistema, lo que le permitirá ingresar de acuerdo a su perfil para administrar y modificar nociones de su negocio. <br /> RNF-08 Uso de datos <br /> No almacena ni divulga información personal del teléfono con el que se ingresó o de la cuenta abierta.|


***
# INTERFAZ GRÁFICA 
## MOCKUPS EN ADOBEXD

***
### Vista general inicial
Al principio se muestra una interfaz con el logo de la plataforma, un fondo opacado relacionado a diversos platillos, y con dos botones esenciales, uno para el cliente-comensal que explorará la página, y el otro para el registro del establecimiento (para que pueda aparecer en la búsqueda del cliente). 

![Vista inicial](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/0f8ae22c41ecdd668f439e3bd0f5f440b03fafab/INICIAL.png)

A continuación, se describe cada una de las ventanas, comenzando por la vista del cliente comensal que no requiere registro, sino que se va directamente a la exploración de lugares cercanos.


### Vista del cliente (comensal)

![cliente](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/55f85c1f6f09f602702c8c84578192791eae2f9a/CLIENTE%201.png)
![cliente1](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/0f8ae22c41ecdd668f439e3bd0f5f440b03fafab/CLIENTE%202.png)
![cliente3](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/0f8ae22c41ecdd668f439e3bd0f5f440b03fafab/CLIENTE%203.png)

### Vista del cliente (Establecimiento)

![establecimiento](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/0f8ae22c41ecdd668f439e3bd0f5f440b03fafab/ESTABLECIMIENTO%201.png)
***

# DIAGRAMAS DE CLASES
![diagrama](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/55f85c1f6f09f602702c8c84578192791eae2f9a/diagrama%20de%20clases%20modificado.jpeg)
***
# DIAGRAMA DE SECUENCIAS
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/049f2de8850a31fd809828cdc74b99dd86f08493/Diagramas%20secuencia.png)

***

# VISTA DE DATOS
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/607080d2d0f7de1e356295846a822c8298a1d0fc/vista%20de%20datos.jpg)


***

# DIAGRAMA DE COMPONENTES
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/607080d2d0f7de1e356295846a822c8298a1d0fc/Diagrama%20de%20componentes.jpg)
***


# DIAGRAMA DE ESTADOS
### Cliente
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/607080d2d0f7de1e356295846a822c8298a1d0fc/Diagrama%20de%20Estado%20cliente.png)

### Establecimiento
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/607080d2d0f7de1e356295846a822c8298a1d0fc/Diagram%20de%20estado%20establecimiento.png)
***


# DIAGRAMA DE DESPLIEGUE
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/607080d2d0f7de1e356295846a822c8298a1d0fc/diagrama%20de%20despliegue.png)
***


# MODELO VISTA CONTROLADOR

***
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/2faf05966b9e154a42ea6e35f626b273df9690f3/MVC.jpg)
Este modelo, es visto como un patrón de arquitectura de software que, utilizando 3 componentes (Vistas, Models y Controladores) separa la lógica de la aplicación de la lógica de la vista en una aplicación. Es una arquitectura importante puesto que se utiliza tanto en componentes gráficos básicos hasta sistemas empresariales; la mayoría de los frameworks modernos utilizan MVC (o alguna adaptación del MVC) para la arquitectura, entre ellos podemos mencionar a Ruby on Rails, Django, AngularJS y muchos otros más.<br /> Permite separar los componentes de nuestra aplicación dependiendo de la responsabilidad que tienen, esto significa que cuando hacemos un cambio en alguna parte de nuestro código, esto no afecte otra parte del mismo. Por ejemplo, si modificamos nuestra Base de Datos, sólo deberíamos modificar el modelo que es quién se encarga de los datos y el resto de la aplicación debería permanecer intacta. Esto respeta el principio de la responsabilidad única. Es decir, una parte del código no debe de saber qué es lo que hace toda la aplicación, sólo debe de tener una responsabilidad. 
Los componentes son:
* MODELO; Se encarga de los datos, generalmente (pero no obligatoriamente) consultando la base de datos. Actualizaciones, consultas, búsquedas, etc. todo eso va aquí, en el modelo.
* CONTROLADOR; Se encarga de... controlar, recibe las órdenes del usuario y se encarga de solicitar los datos al modelo y de comunicárselos a la vista.
* VISTAS; Son la representación visual de los datos, todo lo que tenga que ver con la interfaz gráfica va aquí. Ni el modelo ni el controlador se preocupan de cómo se verán los datos, esa responsabilidad es únicamente de la vista.
<br />Esto lo aplicaremos durante la creación de la plataforma, puesto que a lo largo del proyecto, tenemos reuniones con el cliente quien pide modificaciones, ya sea añadiendo elementos o quitándolos, en ambos escenarios se cuida que dichos cambios no alteren la estructura general, pues significaría costos y desperdicio de recursos,


# RESULTADO

***
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/2faf05966b9e154a42ea6e35f626b273df9690f3/interfaz%20final.png)
Se logró una interfaz agradable con el correcto y debido estudio previo para el establecimiento de paleta de colores, íconos, botones, menús y demás elementos, además de llevar a cabo modificaciones en el diseño de la interfaz por comentarios y sugerencias del cliente. Se usaron herramientas como ADOBEXD para el diseño y Architect para el establecimiento de la lógica relacional, empleando términos como clases, secuencias, estado, y demás que fueron desglosándose a lo largo del documento.


# CONCLUSIÓN

***
La documentación de la arquitectura de un proyecto de software es de suma importancia ya que es la base sobre la que se edifica el sistema, teniendo elementos como los requerimientos, las limitaciones o restricciones, el alcance que definirá el entorno en el que se desenvuelve, el uso de memoria, si se tratará de un elemento portátil, ejecutable, instalable o dinámico perteneciente a una página o plataforma web. Siendo, además, un documento en constante actualización dependiendo las necesidades del cliente y las posibilidades del sistema dentro de un presupuesto. Los analistas y desarrolladores de la plataforma utilizarán este documento para propósitos informativos de entendimiento de la actual arquitectura, y para los propósitos del análisis para decidir si la arquitectura, como es, apoyará los requisitos discutidos con el cliente, sabiendo si cumplirá las expectativas y funcionamiento esperado o tendrá problemas de rendimiento y duración. Si se exigen cambios a la arquitectura, estos cambios deben revisarse con el equipo y es el diseñador de la plataforma quien hará las modificaciones apropiadas entonces a este documento. Se contemplaron desde la interfaz para tener una idea gráfica de funcionamiento, hasta el establecimiento de relaciones y diagramas que fomentan la interacción entre los elementos y sus tributos.

# BIBLIOGRAFÍA

***

* Hernandez, U. (22 de febrero de 2015). codigo. Obtenido de https://codigofacilito.com/articulos/mvc-model-view-controller-explicado
* Zea Ordoñez , M., Honores Tapia , J., & Rivas Asanza, W. (2015). Fundamentos de base de datos. Ecuador: Ediciones utmach.
* Rodriguez, H. (15 de enero de 2014). CEDIA. Obtenido de Documento de Arquitectura de Software: http://repositorio.cedia.org.ec/bitstream/123456789/952/1/Documento%20de%20Arquitectura%20CAD-CAM.pdf