# Introducción

En este articulo se irán comentando una serie de ejercicios, y los métodos destacados mas utilizados con la finalidad de obtener un resumen de las funcionalidades y algunos consejos y así evitar que caigan al olvido durante mi formación. 

## Ejercicio 4 

En este ejercicio teníamos que hacer un sumatorio, pidiendo al usuario que introduzca una fecha y el valor que le quiere sumar. 

### Podemos destacar: 

Las variables que no vayan a ser a nivel de código susceptibles a ser modificadas las podemos declarar con el valor **DEFAULT**

`PARAMETERS p_zdays TYPE datum DEFAULT 14.` 

Otro elemento a destacar és la siguiente linea de codigo: 

`p_zdate+6(2) = '01'.`

La variable _Pzdate_ contiene el valor de la fecha actual, pero después de hacerle esta modificación indicada anteriormente, obtendremos el **primer día del mes actual**

Lo vemos : para el día 10/11/2017 la variable de sistema **Sy-Datum** guarda '20171110' Con el código mostrado le estamos diciendo que los 2 valores siguientes contando a aparir del dígito 6 valdrán ahora '01', dejando la fecha modificada al primer día del mes actual.

## Ejercicio 5

En este ejercicio hemos mostrado los valores de la tabla sflight por pantalla, dejando que el usuario seleccione un par de parámetros para filtrar.

Declaración de las tablas siempre trabajo con tres conceptos: 

### Los types 

         TYPES: BEGIN OF gty_flightstruc,
         carrid    TYPE s_carr_id,
         connid    TYPE s_conn_id,
         fldate    TYPE s_date,
         price     TYPE s_price,
         currency  TYPE s_currcode,
         planetype TYPE s_planetye,
         seatsmax  TYPE s_seatsmax,
         seatsocc  TYPE s_seatsocc.
         TYPES END OF gty_flightstruc.

### Variable de type referenciada al type

`gt_sflight TYPE gty_flightstruc.`

### Variable de tabla referenciada al type

`gt_flightstruc TYPE TABLE OF gty_flightstruc.`

## Consultas Select

    SELECT carrid connid fldate price currency planetype seatsmax seatsocc
    INTO TABLE gt_flightstruc
    FROM sflight
    WHERE carrid EQ p_zcomp AND fldate IN p_zdate1.

Podemos ver una entrada de select donde cargamos los datos de la tabla sfligt a nuestra variable de Type table creada por nosotros y referenciada al types, también declarada por nosotros. 

## Mostrado por pantalla 

     LOOP AT gt_flightstruc INTO gt_sflight.
         WRITE:  /,(10)gt_sflight-carrid,
         ...
     ENDLOOP.

Si nos fijamos estamos recorriendo nuestra tabla interna creada, pero ahora para mostrar los datos tiramos de la variable tipo type creada anteriormente. 

## Ejercicio 6 

La calculadora, trabajamos con los parámetros de la pantalla de selección y una variable que guarda el resultado, concatenando IF ELSE y comprobando que radiobutton esta seleccionado, realizamos una operación o otra

     Para comprobar si un radiobutton esta seleccionado, igualaremos su parámetro a 'X' caso afirmativo estará 
     seleccionado en nuestra pantalla de selección. 

## Ejercicio 7 

En este ejercicio trabajaremos sobre la tabla interna, ajustando la salida a nuestras necesidades. 
En mi caso particular he limitado los datos a través de la consulta, a pesar de que las tablas internas tienen funciones de ordenado y de mostreo limitado de rows, esto puede hacerse desde el mismo SQL: 

     SELECT carrid connid fldate price UP TO 5 ROWS
     INTO TABLE gt_tablefliht
     FROM sflight
     WHERE carrid EQ p_carrid
     ORDER BY price.

## Ejercicio 8 

En este ejercicio hemos trabajado con los field-symbols, estos elementos pueden capturar la row actual del loop y nos permiten modificar su valor. 

     LOOP AT p_gt_struct ASSIGNING <lfs_table>.
        IF <lfs_table>-price > 40000.
        ENDIF.
     ENDLOOP. 

Para este caso estamos recorriendo nuestra tabla interna y cada row del bucle se la asignamos a nuestro field-symbol, de manera que con nuestro field-symbol podemos aplicar condiciones en función del valor que tena asignado en cada iteración. 

Otro concepto trabajado en este ejercicio es el de los mensajes. La trasacción para los mensajes es se91 donde podemos ver un registro de mensajes predefinidos junto con sus ID, podemos crear nuevos mensjaes y mediante el simbolo de _&n_ podemos asignar variables en ese espacio reservado, para llamar a ese mensaje lo haremos así: 

      MESSAGE i018(zre001) WITH contador.

Donde contador es la variable, i018 el ID y (zre001) la clase a la que pertenece el mensaje. 






