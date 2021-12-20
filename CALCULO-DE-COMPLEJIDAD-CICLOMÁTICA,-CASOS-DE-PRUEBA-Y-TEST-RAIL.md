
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
**Grafo de login de establecimiento **
<br /><br />

![GRAFO](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/397212326d1defec578d8ad4573adece810fa27d/casos%20de%20prueba/Imagen1.jpg)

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
3.	Repite: Comprueba que “x” & “y” existen en la base de datos, hasta coincidir dato.<br />
4.	Inicia sesión y abre perfil del comensal.<br />
Por la definición de regiones cerradas, sabiendo que “rr” corresponde a dicho componente, en este caso se tienen los datos y resultados:
V(G) = rr+1; Donde rr=2 regiones cerradas. <br />
V(G) = 2+1<br />
V(G) = 3 <br /><br />
***
<br />

**# 3.	Utilizar las formulas matématicas para determinar la complejidad ciclomatica y determinar cuantos casos de prueba se debe hacer al login.**
<br />
Se considera que ambos grafos trabajados son equivalentes, ya que llevan a cabo las mismas actividades aunque con diferentes interfaces y datos. La lógica se mantiene.
A partir de un grafo de control G=(N, V), donde N es un conjunto de nodos y V un conjunto de arcos entre los nodos, se calcula la complejidad ciclomática de varias maneras que resultan equivalentes. Una es más cómoda para el trabajo manual y las otras para el proceso automático. <br /> <br />
Definición 1: Sean a: número de arcos y n: número de nodos; entonces la complejidad ciclomática o número ciclomático se define como: 
ν(G) = a – n + 2<br />
Donde identificamos en nuestro grafo 5 arcos y 4 nodos.<br />
a=5 ; n=4<br />
V(G) = 5 – 4 + 2<br />
V(G) = 3 <br /><br />
Definición 2: Sea nps el número de nodos con predicado simple (es decir, nodos de los que parten dos caminos); entonces la complejidad ciclomática o número ciclomático se define como: <br />
ν(G) = 1 + nps<br />
En nuestro grafo identificamos 2 predicados simples, correspondientes al modo 2 y 3. Por lo que:<br />
nps = 2<br />
V(G) = 1 + 2<br />
V(G) = 3<br />
<br /><br /><br />
Definición 3: Sea rr el número de regiones rodeadas completamente por arcos del grafo; entonces la complejidad ciclomática o número ciclomático se define como: <br />
ν(G) = rr + 1<br />
En el grafos descrito para el login, se tienen 2 regiones cerradas por el if y la repetición. Teniendo así: 
rr = 2<br />
V(G)= 2 + 1<br />
V(G) = 3<br />
<br />

***

**#  CASOS DE PRUEBA**

***
<br />

![CASO 1](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/264ea690fe4abadbe6afb60b416878adde6a0406/casos%20de%20prueba/Casos%20de%20prueba_page-0001.jpg)
![CASO 2](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/264ea690fe4abadbe6afb60b416878adde6a0406/casos%20de%20prueba/Casos%20de%20prueba_page-0002.jpg)
![CASO 3](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/264ea690fe4abadbe6afb60b416878adde6a0406/casos%20de%20prueba/Casos%20de%20prueba_page-0003.jpg)
![CASO 4](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/264ea690fe4abadbe6afb60b416878adde6a0406/casos%20de%20prueba/Casos%20de%20prueba_page-0004.jpg)
![CASO 5](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/264ea690fe4abadbe6afb60b416878adde6a0406/casos%20de%20prueba/Casos%20de%20prueba_page-0005.jpg)
![CASO 6](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/264ea690fe4abadbe6afb60b416878adde6a0406/casos%20de%20prueba/Casos%20de%20prueba_page-0006.jpg)
![CASO 7](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Casos%20de%20prueba/Casos%20de%20prueba_page-0007.jpg)
![CASO 8](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/Casos%20de%20prueba/Casos%20de%20prueba_page-0008.jpg)

***

**#  TEST CASE EN TEST RAIL**
***

En la siguiente ilustración se muestran los detalles del proyecto a crear en TestRail. Se indica el nombre, la descripción y el repositorio a usar. 
![Caso de Prueba 1](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%201.png)

Una vez creado el repositorio, se muestra la interfaz siguiente, en donde se detallan las pruebas realizadas, en este caso las graficas se encuentran vacías debido a que el proyecto es nuevo. 
![Caso de Prueba 2](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%202.png)

Ahora nos dirigimos a la sección Test Cases, para agregar casos de prueba. Para tener una mejor organización, creamos dos secciones. La primera sección hace referencia al cliente. Indicamos el nombre de la sección y la descripción. 
![Caso de Prueba 3](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%203.png)

Una vez creada la sección, comenzamos a crear los casos de prueba, para ello es necesario basarse de las tablas que ya fueron definidas anteriormente. El primer caso de prueba es “Registro Cliente”. Asignamos el tipo, la prioridad y sus pasos correspondientes. 
![Caso de Prueba 4](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%204.png)

El segundo caso de prueba para la sección Cliente es “Acceso exitoso cliente”. Indicamos el tipo, la precondición y los pasos correspondientes. 
![Caso de Prueba 5](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%205.png)

El tercer caso es “Nombre de usuario no valido”. Los detalles de este caso de prueba se muestran en la siguiente ilustración. 
![Caso de Prueba 6](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%206.png)

El ultimo caso de prueba para la sección cliente es “Contraseña cliente no valida”. Indicamos el tipo, la prioridad, las precondiciones y los pasos a seguir. 
![Caso de Prueba 7](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%207.png)

La sección Cliente quedo estructurada de la siguiente manera. 
![Caso de Prueba 8](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%208.png)

La segunda sección a crear es “Establecimiento”, esta sección contendrá los casos de prueba de los establecimientos. 
![Caso de Prueba 9](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%209.png)

El primer caso de prueba de esta sección es “Registro establecimiento”. Especificamos el tipo, la prioridad, las precondiciones y los pasos que contendrá el caso. 
![Caso de Prueba 10](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2010.png)

El siguiente caso de prueba es “Acceso exitoso establecimiento”. Este caso de prueba hace referencia a cuando el acceso del establecimiento es correcto, para ello indicamos los pasos a seguir para realizar este caso de prueba. 
![Caso de Prueba 11](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2011.png)

El tercer caso de prueba es “Nombre de usuario establecimiento no valido”. Indicamos el tipo del caso, la prioridad que este tiene y las precondiciones con sus respectivos casos a seguir. 
![Caso de Prueba 12](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2012.png)

El ultimo caso de prueba es “Contraseña establecimiento no valida”. Este caso de prueba esta diseñado para cuando la contraseña del establecimiento sea incorrecta. Indicamos la prioridad, el tipo, las precondiciones y los pasos a seguir para realizar este caso. 
![Caso de Prueba 13](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2013.png)

La sección Establecimiento quedo estructurada de la siguiente manera. 
![Caso de Prueba 14](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2014.png)

Para comenzar con la ejecución de los casos de prueba es necesario añadir el proyecto ya creado a Test Run. Indicamos el nombre, la asignación y una pequeña descripción. 
![Caso de Prueba 15](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2015.png)

La interfaz de la sección Test Runs & Results es la siguiente. Aquí, se muestran los casos de prueba ejecutados y el resultado obtenido. 
![Caso de Prueba 16](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2016.png)

Comenzamos a realizar la ejecución del primer caso de prueba. El resultado de este caso fue pasable, teniendo una ejecución de 48 segundos. 
![Caso de Prueba 17](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2017.png)

El segundo caso de prueba a ejecutar es “Acceso exitoso cliente”. La ejecución de este caso también fue pasable. Lo que indica que esta parte del sistema es funcional. 
![Caso de Prueba 18](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2018.png)

El tercer caso de prueba se basa en que el nombre del usuario cliente sea incorrecto, de acuerdo a las pruebas realizadas se obtuvo un resultado pasable, lo que indica que la respuesta del sistema ante este caso es aceptable. 
![Caso de Prueba 19](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2019.png)

El ultimo caso a ejecutar asignado a la sección Cliente, es similar al anterior, solo que este se enfoca en si la contraseña de acceso del cliente es invalida. De ser así, el sistema respondería ante este error de manera idónea. 
![Caso de Prueba 20](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2020.png)

Comienza la ejecución de los casos de prueba de la sección Establecimiento. La primera prueba a realizar es el “Registro del establecimiento”. El resultado de esta prueba es pasable, ya que, se definieron de manera correcto los pasos a seguir para realizar el registro. 
![Caso de Prueba 21](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2021.png)

El siguiente caso de prueba es “Acceso exitoso establecimiento”. El resultado obtenido fue el esperado, debido a que no se localizo ningún tipo de error si el acceso del establecimiento es exitoso. 
![Caso de Prueba 22](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2022.png)

La prueba siguiente se enfoca si el nombre de usuario del establecimiento es invalido, es decir, si se ingresa un usuario incorrecto. En base a la prioridad, y a las precondiciones indicadas, junto con los pasos, se obtuvo un resultado pasable, ya que el sistema esta preparado ante este tipo de error. 
![Caso de Prueba 23](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2023.png)

También, se ejecuto el caso de prueba que se enfoca en si la contraseña ingresada por parte del establecimiento a la hora de ingresar al sistema es incorrecta, en donde, se observa que el resultado obtenido es pasable, ya que, anteriormente, al momento de codificar el sistema se tomo en cuenta este tipo de error. 
![Caso de Prueba 24](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2024.png)

El ultimo caso a ejecutar se centra en si el establecimiento al momento de querer ingresar al sistema ingresa una contraseña incorrecta. La prueba de este caso fue aceptable, debido a que se maneja de manera correcta esta situación, evitando que el sistema deje de funcionar, o bien, que surja otro tipo de error. 
![Caso de Prueba 25](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2025.png)

La grafica de los casos de prueba es la siguiente, en donde se detallan los resultados obtenidos posteriores a la ejecución de los casos de prueba del sistema. 
![Caso de Prueba 26](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2026.png)

El reporte generado es el siguiente, en la siguiente ilustración se muestran las graficas de los casos de prueba ejecutados, así como los resultados obtenidos. 
![Caso de Prueba 27](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2027.png)

También, se detalla la fecha en la que fueron ejecutados los casos de prueba, así como los resultados obtenidos de cada uno. 
![Caso de Prueba 28](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2028.png)

Por último, se detalla la comparación y convergencia de las secciones del proyecto. En este apartado se toman en cuentan todos los casos de prueba definidos, ya sean para la sección “Cliente”, tanto como para la sección “Establecimiento”. 
![Caso de Prueba 29](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/Recursos/Casos%20de%20prueba/Caso%20de%20prueba%2029.png)
