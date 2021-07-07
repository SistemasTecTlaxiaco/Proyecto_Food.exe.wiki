**Calcular la complejidad ciclomática para poder realizar el no de casos de prueba.**
***
<br />

**# 1.	Leer el documento para calcular la complejidad ciclomática de login que se diseño para el acceso al sistema.** <br /><br />
Con base en la documentación proporcionada, se realizarán los grafos sabiendo que en principio cada instrucción se representará como un nodo. Ahora bien, existen dos tipos de instrucción: 
a)	Las que tienen un sucesor único, como las asignaciones y las instrucciones de lectura;
b)	Las que tienen dos o más sucesores posibles, como el if, la Condición del for y el case. 
Las instrucciones con sucesor único, es decir las secuenciales, se llegan a representar con una sola en cada nodo o varias de ellas en uno solo, ya que si se ejecuta la primera se ejecutarán las siguientes una tras otra.
Lo principal en esta práctica, es calcular la complejidad ciclomatica. Sabiendo que, la Complejidad Ciclomática (en inglés, Cyclomatic Complexity) es una métrica del software en ingeniería del software que proporciona una medición cuantitativa de la complejidad lógica de un programa. Es una de las métricas de software de mayor aceptación, ya que ha sido concebida para ser independiente del lenguaje.
Se consideran además, tres métodos o definiciones para el cálculo de complejidad ciclomatica; la clásica, por predicados simples y por regiones cerradas.  También se determina el camino general, el las corto y los posibles casos, sabiendo que cada camino en un grafo puede convertirse en un vector de dimensión igual al número de arcos en el grafo. Cada elemento del vector corresponde a un arco y puede tomar los valores cero o uno, dependiendo de si el arco correspondiente participa en el camino o no.
Todo lo anterior ayuda a formar el test case. Un caso de prueba o test case es, en ingeniería del software, un conjunto de condiciones o variables bajo las cuales un analista determinará si una aplicación, un sistema software (software system), o una característica de éstos es parcial o completamente satisfactoria. Para cumplir y monitorizar los casos de prueba posibles, se ocupará Test Rail; TestRail es una solución de gestión de casos de prueba para aseguramiento de la calidad (QA) y equipos de desarrollo, que está diseñada para ayudar a los usuarios a organizar, gestionar y rastrear el proceso de prueba del software de la empresa.

***
<br />
**# 2.	Diseñar el grafo de login para calcular la complejidad por medio de la técnica de las regiones y determinar el número de caminos que ejecuta el login. ** 
<br /><br />
**Grafo de login de establecimiento** <br /><br />
[grafo login establecimiento](https://drive.google.com/file/d/1BhPvUvUCFNqdjxpiPV3gSkirHLycLGS5/view?usp=sharing)
Considerando que x es el teléfono del establecimiento y “y” es la contraseña del mismo, con el que se registró. Se llevan a cabo los siguientes sucesos. En donde se leen los datos, se verifica que los campos no estén vacíos y se restringe el teléfono a 10 dígitos, así como la contraseña a 8 caracteres. Si pasa ello, se verifica la existencia en la base de datos, repitiendo este proceso hasta que coincida el usuario y contraseña, momento en el que avanza a la apertura del perfil del establecimiento. Con los que finaliza el grafo. 
<br />
1.	Escribe “x” y “y” en el formulario de inicio de sesión. El programa lee los datos. 
2.	Si ((x!= Null) & (y!= Null)) & ((x.length ==10) & (y.length ==8)) entonces:
3.	Repite: Comprueba que “x” & “y” existen en la base de datos, hasta coincidir dato.
4.	Inicia sesión y abre perfil del establecimiento.
Por la definición de regiones cerradas, sabiendo que “rr” corresponde a dicho componente, en este caso se tienen los datos y resultados:
V(G) = rr+1; Donde rr=2 regiones cerradas. 
V(G) = 2+1
V(G) = 3 
<br /><br />
**Grafo de login del usuario comensal** <br /><br />
Considerando que x es el teléfono del comensal y “y” es la contraseña del mismo, con el que se registró. Se llevan a cabo los siguientes sucesos. En donde se leen los datos, se verifica que los campos no estén vacíos y se restringe el teléfono a 10 dígitos, así como la contraseña a 8 caracteres. Si pasa ello, se verifica la existencia en la base de datos, repitiendo este proceso hasta que coincida el usuario y contraseña, momento en el que avanza a la apertura del perfil del comensal Con los que finaliza el grafo. 

1.	Escribe “x” y “y” en el formulario de inicio de sesión. El programa lee los datos. 
2.	Si ((x!= Null) & (y!= Null)) & ((x.length ==10) & (y.length ==8)) entonces:
3.	Repite: Comprueba que “x” & “y” existen en la base de datos, hasta coincidir dato.
4.	Inicia sesión y abre perfil del comensal.
Por la definición de regiones cerradas, sabiendo que “rr” corresponde a dicho componente, en este caso se tienen los datos y resultados:
V(G) = rr+1; Donde rr=2 regiones cerradas. 
V(G) = 2+1
V(G) = 3 
***
<br />

**# 3.	Utilizar las formulas matématicas para determinar la complejidad ciclomatica y determinar cuantos casos de prueba se debe hacer al login.**
<br />
Se considera que ambos grafos trabajados son equivalentes, ya que llevan a cabo las mismas actividades aunque con diferentes interfaces y datos. La lógica se mantiene.
A partir de un grafo de control G=(N, V), donde N es un conjunto de nodos y V un conjunto de arcos entre los nodos, se calcula la complejidad ciclomática de varias maneras que resultan equivalentes. Una es más cómoda para el trabajo manual y las otras para el proceso automático. <br />
Definición 1: Sean a: número de arcos y n: número de nodos; entonces la complejidad ciclomática o número ciclomático se define como: 
ν(G) = a – n + 2
Donde identificamos en nuestro grafo 5 arcos y 4 nodos.
a=5 ; n=4
V(G) = 5 – 4 + 2
V(G) = 3 <br />
Definición 2: Sea nps el número de nodos con predicado simple (es decir, nodos de los que parten dos caminos); entonces la complejidad ciclomática o número ciclomático se define como: 
ν(G) = 1 + nps
En nuestro grafo identificamos 2 predicados simples, correspondientes al modo 2 y 3. Por lo que:
nps = 2
V(G) = 1 + 2
V(G) = 3
<br />
Definición 3: Sea rr el número de regiones rodeadas completamente por arcos del grafo; entonces la complejidad ciclomática o número ciclomático se define como: 
ν(G) = rr + 1
En el grafos descrito para el login, se tienen 2 regiones cerradas por el if y la repetición. Teniendo así: 
rr = 2
V(G)= 2 + 1
V(G) = 3
<br />

***

**#  CASOS DE PRUEBA**

***
<br />
Casos de prueba cliente 
CP-001 Registro cliente
Nombre del proyecto:	Food_exe	Prueba Diseñada por:	Dulce Belem Mendoza Acuña
ID caso de prueba:	CP-001	Fecha de diseño: 	28/06/21
Prioridad (A/M/B):	A	Fecha de Ejecución: 	03/07/21
Nombre del módulo:	Login cliente.
Título de la prueba:	Registro cliente.
Descripción:	Validar la creación de un nuevo usuario cliente. 
Precondiciones:	Datos del usuario cliente a registrar.
Dependencias:	Ninguna.
Paso	Descripción	Datos de prueba	Resultado esperado	Resultado actual	Estado (Paso/Fallo)	Notas
1	Ingreso a la página	https://foodexe.herokuapp.com/registro_cliente	Página login registro cliente			
2	Ingresar nombre de usuario					
3	Ingresar contraseña					
4	Ingresar teléfono					
5	Clic en botón “Registrar”		Página de inicio cliente			
Postcondiciones:	El sistema debe de cargar la página inicial para el cliente con todas las secciones asignadas al perfil. 

