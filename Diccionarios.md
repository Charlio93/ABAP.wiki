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

