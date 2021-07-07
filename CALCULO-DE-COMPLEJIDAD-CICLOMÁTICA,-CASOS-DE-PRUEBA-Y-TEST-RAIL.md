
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
![CASO 7](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Casos%20de%20prueba_page-0007.jpg)
![CASO 8](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Casos%20de%20prueba_page-0008.jpg)
![CASO 9](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Casos%20de%20prueba_page-0009.jpg)

***

**#  TEST CASE EN TEST RAIL**
***

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0001.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0002.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0003.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0004.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0005.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0006.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0007.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0008.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0009.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0010.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0011.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0012.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0013.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0014.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0015.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0016.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0017.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0018.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0019.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0020.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0021.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0022.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0023.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0024.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0025.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0026.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0027.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0028.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0029.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0030.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0031.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0032.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0033.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0034.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0035.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0036.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0037.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0038.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0039.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0040.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0041.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0042.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0043.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0044.jpg)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/master/casos%20de%20prueba/Ejecuci%C3%B3n%20de%20pruebas_page-0045.jpg)
