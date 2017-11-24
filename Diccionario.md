El Diccionario en ABAP nos ayudan a administrar las definiciones de los datos, les damos estructura, les ponemos mascaras, formato... Es decir controla toda la información de datos y sus esructuras 
Podríamos diferenciar los siguientes componentes: 

* Dominios
* Elementos de datos 
* Tablas
* Vistas 
* Ayudas 

   Para acceder al diccionario podemos usar la transacción **se11** o el genérico **se80**

## Dominios

Los dominios nos ayudan a darle una estructura a los campos, con una cantidad de parámetros considerable (longitud, tipo, tipografía...) Ademas podemos controlar un ámbito de valores como: 

* Valores discretos --> Definimos una serie de valores obligatorios para un campo, similar a un combobox
* Valores dentro de un rango --> Similar a los discretos establecemos un rango de valores alfanuméricos
* Valores dentro de una tabla de configuración --> podemos definir los rangos también a partir de una tabla existente 

## Elementos de datos 

Son elementos que se vinculan a un dominio en concreto, pueden ser modificados por el usuario y nos ayudan a asignar estructuras para variables, campos de tablas o tablas.

## Tablas 
En las tablas podemos agrupar los campos y asignarlos a elementos de datos concretos.
   
          Para rellenar las tablas podemos usar la Transacción **sm30** y para comprobar los datos registrados en ella 
          podemos utilizar la transacción **se16n**

En las tablas recordamos que podemos establecer claves foraneas. La dirección de las claves foraneas és la siguiente: 
Si a la tabla > A > le añado una FK y la relaciono con un campo de otra tabla, > B > , significa que la tabla > A > va a **DEPENDER** de la > B >, de manera que si en > B > no existe el valor del campo que forma parte de la FK, en la tabla > A > obtendremos un error. 

           ( A --- FK ---> B      =>      A --- depende ---> B )

Las tablas tienen una pestaña llamada **Labels** es en este lugar donde deberemos definir los nombres de las cabeceras de los datos, como estamos trabajando ya en capa cliente ha de adecuarse a ellos. 

Existen muchos tipos de tablas, pero las mas importantes son las custom y las master 

### Tablas custom 

Son tablas que utilizamos para añadir información que no son datos reales proporcionados por el cliente, són mas bien tablas de consultas de datos internos, como por ejemplo una tabla que contengo los turnos de una oficina seguidos de una descripción. 

### Tablas Master 

Este tipo de tablas son las que contendrán la información básica del cliente los datos reales 

## Vistas 

Las vistas en SAP tienen mucha importancia, sobre todo para las tablas custom. Para las tablas Master no tiene sentido hacer vistas, porque en muchos casos la información que contiene es abstracta y no puede ser modificada, ya que muchas veces en una celda puede contenerse otra tabla. (Las tablas Master no acaban de ser una tabla de objetos, pero es algo similar). 

Siempre que queramos hacer una vista simplemente con la transacción **se11** creamos una nueva vista, la asociamos a una tabla y en la pestanya _view-fields_ asignamos los campos que queremos mostrar. 

Para consolidar los cambios iremos a _Utilidades->Generador actualiz.tab_ y siempre que hagamos una modificación de la vista deberemos pasar por este proceso.  
      
 
## Ayudas 

Una ayuda para búsqueda es un objeto del diccionario ABAP que nos ayuda a abstraer cierta información de una tabla a través de uno o varios campos de la misma. 
Existen dos tipos de ayudas de búsqueda:

* Elementales --> Determina las entradas posibles
* Compuesta --> consta de varias ayudas para la búsqueda elemental 

Las ayudas son muy sencillas de utilizar simplemente al crearla le asignamos la tabla fuente, los parámetros que queremos para el "dialog" y después asignamos los campos que queremos mostrar, teniendo en cuenta si estos campos son de entrada o de salida. 
Por ultimo, tenemos que asignar la LPOS y SPOS (aunque desconozco su funcionalidad, simplemente asignando un indice numérico para ambos campos y para cada row sera suficiente)

## Type Pools 

Los type pools en ABAP tienen diversas funcionalidades, normalmente tal y como indica el nombre pueden servir para definir un conjunto de estructuras, una manera mas de encapsular codigo y tenerlo globalizado y estructurando dejando mas limpios nuestros reports. 

Veamos una declaración: 

_En la pantalla de creación de type pool en la transacción se11_

     TYPE_POOL zpomelo. 

     DATA: BEGIN OF zpomelo_estruct_1, 
           ....
           ....

     DATA: BEGIN OF zpomelo_estruct_n, 
           ....
           ....


_En nuestro report_ 

     TYPE-POOLS: zpomelo. 
     DATA: estruct_1 TYPE zpomelo_estruct_1.  


Aunque parezca una funcionalidad potente, hemos de tener cuidado con la modificación de los TYPE_POOLS una vez utilizados en los códigos, porque si en algún momento decidimos modificar algún campo del TYPE-POOL puede afectar a varios programas que no contemplábamos arriesgando la integridad de estos. 

**POR ESE MOTIVO NO RECOMENDARÍA UN USO EXCESIVO...**

Una funcionalidad útil para los TYPE-POOLS en cambio, consiste en declarar constantes, que posteriormente podremos utilizar en código para evitar _hardcodear_ nuestro código, de esta manera tenemos todas las constantes definidas y controladas en un lugar concreto. 
 



