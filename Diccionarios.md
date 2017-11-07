Los Diccionarios en ABAP se componen por varios componentes, trabajaré con: 
* Dominios
* Elementos de datos 
* Tablas
* Vistas 
* Ayudas 

   Para acceder al diccionario podemos usar el se11 o el genérico se80

## Dominios

Los dominios nos ayudan a darle una estructura a los campos, con una cantidad de parámetros considerable (longitud, tipo, tipografía...) Ademas podemos controlar un ámbito de valores como: 

* Valores discretos --> Definimos una serie de valores obligatorios para un campo, similar a un combobox
* Valores dentro de un rango --> Similar a los discretos establecemos un rango de valores alfanuméricos
* Valores dentro de una tabla de configuración --> podemos definir los rangos también a partir de una tabla existente 

## Elementos de datos 

Son elementos que se vinculan a un dominio en concreto, pueden ser modificados por el usuario y nos ayudan a asignar estructuras para cada campo en la tabla. És decir todos los campos de la tabla pueden tener elementos de datos, que estos a su vez están vinculados con los dominios, recordamos que son los responsables de dar una estructura definida. 

## Tablas 
En las tablas podemos agrupar los campos y asignarlos a elementos de datos concretos.
   
     Para rellenar las tablas podemos usar la Transacción **sm30** y para comprobar los datos de una tabla podemos 
     utilizar la transacción **se16n**

En las tablas recordamos que podemos establecer claves foraneas. La dirección de las claves foraneas és la siguiente: 
Si a la tabla A le meto una FK a una tabla B, significa que la tabla A va a DEPENDER de la B, de manera que si en B no existe el valor del campo que forma parte de la FK, en la tabla A obtendremos un error. 

           ( A --- FK ---> B      =>      A --- depende ---> B )

## Vistas 

## Ayudas 

Una ayuda para búsqueda es un objeto del diccionario ABAP que nos ayuda a abstraer cierta información de una tabla a través de uno o varios campos de la misma. 
Existen dos tipos de ayudas de búsqueda:

* Elementales --> Determina las entradas posibles
* Compuesta --> consta de varias ayudas para la búsqueda elemental 

Las ayudas son muy sencillas de utilizar simplemente al crearla le asignamos la tabla fuente, los parámetros que queremos para el "dialog" y después asignamos los campos que queremos mostrar, teniendo en cuenta si estos campos son de entrada o de salida. 
Por ultimo, tenemos que asignar la LPOS y SPOS (aunque desconozco su funcionalidad, simplemente asignando un indice numérico para ambos campos y para cada row sera suficiente)


