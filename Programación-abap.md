Las transacciones que mas utilizaremos para empezar a programar en ABAP son 

* Reports (se38)     --> Son programas sencillos cuya finalidad suele ser mostrar un listado con una serie de información filtrada
* Funciones (se 37)  --> Reciben unos parámetros de entrada y retornan unos de salida. Son de carácter global, de manera que podremos llamar a estas "cajas negras" desde cualquiera de nuestros reports.   
* Clases (se 24)     --> Lo que se conoce en la programación orientada a objetos como Objeto 

     Tip: Siempre que necesitemos ayuda acerca de cualquier sintaxis en SAP, colocando el cursor sobre el elemento y 
     pulsando F1 podremos acceder a su ayuda particular. 

# Reports 

Accederemos a la transacción se38 para crear uno nuevo. En el primer dialogo de creación del Report tendremos varias opciones para escojer que afectaran al comortamiento de nuestro programa, la mas importantes són: 

* Include        --> Son de carácter global, constituyen un fragmento de código que puede invocarse desde otros programas 
* Executable     --> El radicional programa con inicio y fin que ejecutara todas sus instrucciones hasta terminar su proceso

# Eventos

Los eventos nos sirven para estructurar nuestro código en función del _tempo_ del programa. Un prorama compilado en sap dispone de varias fases por las que ira transcurriendo, en cada una de estas fases nosotros podremos añadir sentencias. De esta manera tenemos un control total en todo momento de la aplicación, ya que podemos ejecutar diferentes sentencias en diferentes estados dentro de la vida del programa.

Como he mencionado anteriormente hay varios eventos pero los que considero mas importantes son los siguientes 5, se encuentran ordenados de manera temporal:  

* Inicialitzaion --> fase de inicialización de parámetros y criterios de selcción
* Output selection screen --> Fase que se encuentra justo antes de pintar la pantalla de selcción (BUCLE)
* At selection screen --> Controla la entrada de datos por el usuario (BUCLE)   
* Start_of_Selection --> Momento de selcción de los datos por el usuario
* End_of_Selection --> Momento para mostrar los datos requeridos por pantalla

Output selection y At selection screen son dos eventos que un momento dado del programa se encuentran en un bucle infinito esperando una respuesta por parte del usuario, en el momento que el usuario asigna un valor o realiza una acción que nosotros consideremos se saldrá de este bucle y seguira realizando lso eventos restantes hasta llegar al final de la vida de este. 

Cabe destacar que en la fase de bucle de eventos no deberemos hacer ningún tipo de modificación de variables, ya que estas se perderían, todas las declaraciones deberían encontrarse en el evento del INICIALITZATION si queremos que no pierdan.  

# Include

El uso de includes en ABAP es muy importante nos ayuda a modular el código y hacerlo mucho mas inteligible. De hecho existen algunos estándares de includes que deben tenerse en cuenta: 

* nombre_programa_top   --> Incluiremos todas aquellas variables susceptibles a ser modificadas
* nombre_programa_sel   --> Diseñaremos la pantalla de selección


# Declaración de variables

Las variables deben siempre assignarse a un TYPE. Para abap este es un paso importante, así como en java, asignas simplemente el tipo de variable, en ABAP los tipos de variables pueden contener muchisima información des de funcionalidades ayudas, textos y traducciones, por tanto es interesante siempre que declare una función comprobar que no existe antes un data element que se ajuste a nuestras necesidades, de lo contrario seria conveniente declararlo completando toda su información. 

Siempre que se declare una variable por la referencia **TYPE** _SAP_ buscará el elemento indicado a continuación en su propio diccionario. Sin embargo si quieres declarar variables de rango y vas a utilizar sentencias de referencia como **LIKE o FOR** en ese caso el elemento que se indique a continuación deberá ser una variable que exista en nuestro código 


# Declaración de rangos 

Los rangos son muy útiles para acotar nuestras búsquedas o tablas internas. 

Para declarar los rangos en  la pantalla de selección lo haremos así 
    
     SELECT-OPTIONS p_carrid FOR gs_sflight-carrid.

Donde **P-carrid** es el nombre del parametro que usaremos y **gs_sflight-carrid** es el campo de la tabla interna que contiene el abanico de valores de selección para nuestro rango. 

Existen diversas formas de utilizarlo, la mayoría de las veces lo usaremos en filtros de SQL, para ello añadiremos a nuestra consulta la siguiente sentencia WHERE:
     
    WHERE carrid IN p_carrid. 

# Tablas internas

Para entender como funcionan las tablas en ABAP deberemos entender dos conceptos: 

### Estructuras

Por redundante que parezca antes de declarar una estructura debe declararse la estructura de esa estructura, lo haremos así: 

     TYPES: BEGIN OF estruct1,
             carrid    TYPE s_carr_id,
             connid    TYPE s_conn_id,
             fldate    TYPE s_date,
             price     TYPE sflight-paymentsum.
     TYPES END OF estruct1.

En este ejemplo podemos ver como declaramos la estructura de nuestra estructura asignando campos de una tabla ya existente (sflight)

El siguiente paso sera declarar esta estructura como una variable que podemos usar luego a modo de estructura: 
     gt_sflight TYPE estruct1. 

### Tablas

Una vez declarada la estructura, declararemos la tabla interna: 
     gt_flighttabla TYPE TABLE OF estruct1.

Si nos fijamos la tabla interna tambien la declaramos a partir de la estructura que a su misma vez anteriormente hemso utilizado para declarar una variable de estructura para nuestro código. 

## Obtención de datos 

La obtención de datos la haremos a partir de la tabla madre que contiene los datos en questión y la pasaremos a nuestra tabla interna declarad: 

    SELECT carrid connid fldate paymentsum
    INTO TABLE gt_flighttabla
    FROM sflight

## Mostreo de datos 

Para mostrar por pantalla los datos de una tabla interna utilizaremos el bucle destinado a ello, el **LOOP**.
Además esta vez utilizaremos la estructura que habíamos declarado antes donde volcaremos la información de nuestra tabla interna sobre esta estructura para mostrar los datos, veamoslo:  

    LOOP AT gt_flighttable INTO  gt_sflight.
    WRITE: /, (15)gt_sflight-carrid,
              (15)gt_sflight-connid,
              gt_sflight-fldate,
              gt_sflight-price.
    ENDLOOP.

## Funciones de las tablas internas. 

Las tablas internas **NO** pueden ser consultadas mediante sentencias SQL, sin embargo tenemos varias opciones para trabajar con ellas. A continuación se listaran algunas de ellas 

### Read Table

Esta sentencia de busca es muy eficiente para localizar registros únicos y concretos, es decir si tenemos la clave de un registro al cual queremos acceder podemos usar esta sentencia.
 
    READ TABLE gt_intern INTO gs_intern WITH KEY g_carrname.

Traducido, leemos la tabla a partir de nuestra estructura y buscamos si algun campo de esta tabla contiene como clave el valor de la variable **g-carrname** En caso de que no lo encuentre el valor de la variable de sistema _sy-subrc_ sera modificada al valor 4

### LOOP 

Existe un bucle personalizado para recorrer las tablas, las podemos recorrer sobre estructuras o sobre los field-symbols, que veremos mas adelante... 

Lo vemos: 
    LOOP AT gt_sflight INTO gs_sflight.
    ...
    ENDLOOP. 

En este caso recorremos las _rows_ de la tabla sobre su propia estructura interna y para cada iteración podemos realizar condiciones, llamadas a funciones, creación de tablas o estructuras... 

### APPEND / MODIFY

Estas sentencias nos permiten añadir o modificar registros determinados para ello evidentemente deberemos estar dentro de un _LOOP_. 

La sentencia **APPEND** nos permite añadir sobre una tabla las ultimas modificaciones realizadas. Lo vemos: 

        gs_intern-carrid = g_carrname. 
        gs_intern-disponibles = ( gs_sflight-seatsmax - gs_sflight-seatsocc ).
        APPEND gs_intern TO gt_intern.

Como podemos observar asignamos unos valores a los campos de la tabla _gt-intern_ y despues hacemos el _APPEND_ 

La sentencia **MODIFY** funciona parecido solo que si viene precedida de una lectura de linea (read-table o field-symbol) podremos modificar esa linia en contexto. Lo vemos: 

    READ TABLE gt_intern INTO gs_intern WITH KEY g_carrname.
    IF sy-subrc IS INITIAL. 
        gs_intern-disponibles = gs_intern-disponibles + ( gs_sflight-seatsmax - gs_sflight-seatsocc ).
        MODIFY TABLE gt_intern FROM gs_intern .
    ENDIF.

Como vemos primero comprobamos que realmente hemos obtenido la linea con la clave indicada, después le modificamos el cambio y para finalizar sentenciamos la modificación para dejar constancia de nuestros nuevos datos. 


# Field Symbols

Los field Symbols son unos apuntadores de memoria que pueden utilizarse para realizar modificaciones en el contenido de las tablas. Los podemos declarar de esta forma: 

    FIELD-SYMBOLS <lfs_table> TYPE gty_flightstruc.

Donde _lfs-table_ es el nombre del field Symbol y _gty_flightstruc_ es el _BEGIN OF_ o la estructura que hayamos declarado.

Podemos acceder a modificar cualquier campo de la tabla mediante una sentencia parecida a esta: 
   <lfs_table>-price = <lfs_table>-price * 3.

# Subrutinas

Las subrutinas son una especie de métodos que se declaran de manera local en nuestro codigo y que realizan una serie de funciones que necesitemos en código, ejemplos de subrutinas pueden ser, impresión de una tabla, cualquier acción de mantenimiento de una tabla, cálculos... 

     Todas las subrutinas pueden incluirse dentro de un mismo **include**!

La estructura que utilizaremos para declarar nuestras subrutinas es la siguiente: 

     *Inicio del include mi_include 
      
      FORM 1
         _código_
      ENDFORM
      ...
      FORM n
         _código_
      ENDFORM

     *Inicio del include mi_include 

Para llamar luego a nuestra subrutina particular utilizaremos la siguiente sentencia, donde lo necesitemos dentro de nuestro código: 

     PERFORM _nombre del form_ 

Añadir que en las subrutinas podemos pasar variables que esten declaradas en nuestro código y las podemos pasar de dos maneras: 

* USING --> Paso por valor
* CHANGING --> Paso por referéncia 

Ejemplo: 
    PERFORM Show_data USING gt_flightstruc.

Como podemos observar estamos llamando a una subrutina que al parecer nos mostrara los datos de una tabla interna y la estamos pasando en modo _Changing_ por lo que si modificamos en la subrutina esta tabla interna, la tabal declarado en el código se vera afectada por estas modificaciones. 

# Las clases 

Es muy sencillo programar en ABAP con programación POO, para hacer una clase deberemos hacer lo siguiente: 

### Declarar su estructura 

En este apartado simplemente declararemos cuantos métodos tiene nuestra clase y como se llaman, y las variables que necesitaremos junto con el tipo 

 
      CLASS c_miclase DEFINITION.
        PUBLIC SECTION.
        METHODS: imprimir, saludo.
        PRIVATE SECTION.
        DATA: contador TYPE i VALUE 123.
      ENDCLASS.

Las clases como podemos ver disponen de secciones **publicas** o **privadas**. Por defecto dejaremos que los metodos sean públicos si deseamos llamarlos desde fuera y las variables las podemos declarar como privadas.

### La implementación

En esta sección deberemos especificar que hacen nuestros métodos, es decir, programaremos los métodos   

     CLASS c_miclase IMPLEMENTATION.
        METHOD imprimir.
        contador = contador + 1.
        WRITE :/ 'El valor es:' , contador.
        ENDMETHOD.
     ENDCLASS.

En este caso solo hemos declarado un método llamado imprimir, que suma uno al valor predefinido de la vaiable de la clase anteriormente declarada.


### Instancia de la clase

Una vez tenemos la clase declarada y funcional solo deberemos invocarla en nuestro código :


     DATA: myclase TYPE REF TO c_miclase.
     CREATE OBJECT myclase.
     CALL METHOD myclase->imprimir.

Como podemos observar primero la instanciamos en nuestro código y después llamamos a los metodos de esa cloase, cuando queramos y tantas veces como queramos.

# Macros 

Las macros son fragmentos de código que pueden declararse en el TOP con la finalidad de evitar repeticiones de código, funcionan parecido a las subrutinas pero de alguna manera son algo mas sencillas. Además simplifican mucho la llamada dentro de código. 

Lo vemos: 

    DEFINE lineacab.
      hline-typ  = &1.
      hline-key  = &2.
      write &3 to texto.
      hline-info = texto.
      append hline to ti_cabecera.
      clear texto.
    END-OF-DEFINITION.

Y en código las llamamos así 

    lineacab 'H' space 'Reporte de Facturas 2.0'.

Como podemos ver primero nombramos la macro que queremos luego sucesivamente le damos los valores de las variables que necesitamos en la macro (&1, &2..). Pueden llamarse las veces que se quiera y además cuando creamos una macro se genera un directorio en nuestro report con el nombre de macros que contiene todas las macros que hemos declarado. 

 

