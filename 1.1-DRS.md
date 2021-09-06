# ÍNDICE
<br/>
* LISTA DE FIGURAS <br/>
* LISTA DE TABLAS <br/>
* INTRODUCCIÓN	<br/>
* PARTICIPANTES EN EL PROYECTO	<br />
* OBJETIVOS DEL SISTEMA <br />
* REQUISITOS DE INFORMACIÓN <br />
* REQUISITOS FUNCIONALES <br />
* DEFINICION DE ACTORES	<br />
* CASOS DE USO <br />
* REQUSITOS NO FUNCIONALES<br />
* MATRIZ DE RASTREABILIDAD<br />
* CONCLUSIONES	<br />
* BIBLIOGRAFÍA	<br />

***

# LISTA DE FIGURAS
<br />
* Ilustración 1 Definicion de actores <br />
* Ilustración 2 Actores <br />
* Ilustración 3 Caso de uso del usuario <br />
* Ilustración 4 Casos de uso del sistema <br />
* Ilustración 5 Requisitos no funcionales<br />
* Ilustración 6 Matriz de rastreabilidad<br />

***

# INTRODUCCIÓN
<br />
En promedio, las organizaciones de servicios de campo que utilizan el software de programación dinámica de recursos (DRS) de Kirona aumentan la productividad de sus trabajadores de campo en un 25%, independientemente de su tamaño o del sector industrial en el que operan.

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
# OBJETIVOS DEL SISTEMA <br />
* OBJ-01 Gestionar información del menú sobre establecimientos de comida cercanos.
* OBJ-02 Desarrollar un sistema para establecimientos de comida de la heroica ciudad de Tlaxiaco y sus alrededores.
* OBJ-03 Ayudar a turistas o personas en búsqueda de establecimientos de comida a visualizar y comparar precios/opciones de menú en un área específica.
* OBJ-04 Implementar el alcance de redes sociales para la difusión de establecimientos.
* OBJ-05 Aprovechar la versatilidad de plataformas para digitalizar la consulta de menús de establecimientos de comida.
* OBJ-06 Llevar un control automatizado sobre la administración de menús de establecimientos de comida. 
* OBJ-07 Brindar un servicio eficiente a los clientes de los distintos establecimientos de comida del lugar.

***
# REQUSITOS FUNCIONALES <br/>
_Del usuario/cliente:_
* RF-01 Visualizar mapa de establecimientos cercanos.
* RF-02 Visualizar comparación de precios
* RF-03 Leer código QR ligado al menú
* RF-04 Permitir selección de platillos.
* RF-05 Elegir número de mesa
* RF-05 Compartir en redes sociales para descuento


_Del administrador del establecimiento:_
* RF-07 Registrar pago
* RF-08 Entregar pedido
* RF-09 Establecer menú
* RF-10 Establecer ofertas
* RF-11 Elegir redes sociales disponibles
* RF-12 Administrar estado de pedido
* RF-13 Administrar estado de mesas

**REQUISITOS FUNCIONALES DEL SISTEMA**

* RF-14 Geolocalización del establecimiento: Colocar de acuerdo a la geolocalización del establecimiento, la marca de ubicación cercana.
* RF-15 Visualización de ofertas cercanas: Implementar la visualización de ofertas cercanas, facilitando elegir el establecimiento.
* RF-16 Comparación de precios: La base de datos accede y compara precios de distintos establecimientos en un mismo rango.
* RF-17 Valores aceptados: Aceptar solo valores numéricos enteros dentro del rango de mesas previstas.
* RF-18 Identificación en la base de datos: Establecer un identificador por usuario, borrar al abandonar mesa.
* RF-19 Configuración del establecimiento: Configurar estado de los pedidos, descuentos, mesas desde el administrador del negocio.
* RF-20 Manejo de errores: Notificar posibles errores al administrador.

***
# DEFINICION DE ACTORES <br/>
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/607080d2d0f7de1e356295846a822c8298a1d0fc/definicion%20de%20actores.png)<br/>
_Ilustración 1: Definición de actores_
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/607080d2d0f7de1e356295846a822c8298a1d0fc/definicion%20de%20actores%202.png)
_Ilustración 2: Actores_

***
# CASO DE USOS <br />
A continuación se muestra la esquematización de casos de usos considerados durante el proyecto con base en los requisitos funcionales. </br>
## CASOS DE USO DEL USUARIO
</br>

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/607080d2d0f7de1e356295846a822c8298a1d0fc/CASO%20USO%201.png)
![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/607080d2d0f7de1e356295846a822c8298a1d0fc/CASO%20USO%202.png)
_Ilustración 3: Casos de usos del usuario_

## CASOS DE USO DEL SISTEMA
</br>

![](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/43c0731e12e110c63bd1f69f812711163dac4756/CASO%20USO%203.png)
_Ilustración 4: Casos de usos del sistema_

***
# REQUISITOS NO FUNCIONALES<br />
_Del producto_
* RNF-01 Tiempo de respuesta;
Realizar toda funcionalidad de la plataforma y transacciones, respondiendo en menos de 5 segundos.
* RNF-02 Eficiencia;
Operar adecuadamente con más de 1000 clientes simultáneos en diferentes establecimientos.
* RNF-03 Actualización;
Modificar información en la base de datos y reflejar cambios en menos de 5 segundos.
* RNF-04 Facilidad de uso;
El cliente puede visualizar el menú dentro o fuera del establecimiento.
* RNF-05 Seguridad;
Usar de forma anónima y libre, sin registro.
Acceder al inicio de sesión de otras plataformas para difusión.
Borrar los datos de la red social con que habilitó descuento, una vez abandone la mesa ocupada.
* RNF-06 Usabilidad;
Contar con módulo de ayuda.
* RNF-07 Fiabilidad;
Notificar en caso de fallo al administrador del establecimiento.

_Externos_
* RNF-08 Uso de datos;
No almacena ni divulga información personal del teléfono con el que se ingresó o de la cuenta abierta.
* RNF-09 Portabilidad;
No requiere de otros sistemas al ser una plataforma, pero depende del acceso a internet.
Utilizar sin instalar ningún software, además de un navegador web.
Compatible con los navegadores web: Chrome, Firefox, Internet Explorer.
* RNF-10 Entorno;
Requiere acceso a un celular, tableta o dispositivo con escáner de código de barras.

![Requisitos no funcionales](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/984e3384d93b471008b2e6f9cca058c72ffeb935/RNF.png)
_Ilustración 5: Requisitos no funcionales_

***
# MATRIZ DE RASTREABILIDAD<br />
![MATRIZ DE RASTREABILIDAD DE OBJETIVOS](https://github.com/SistemasTecTlaxiaco/Fundamentos-Ing.-Software/blob/8176b36fdd4fcea8d8d0633e7622d00526a246e8/MATRIZ%20RASTREABILIDAD.png)<br/>
_Ilustración 6: Matriz de rastreabilidad_
