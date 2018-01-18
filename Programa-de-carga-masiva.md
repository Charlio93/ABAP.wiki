# Introducción 

Este programa pretende realizar una carga masiva de contratos a través de un fichero veremos que clases hay que referenciar que clases debemos heredar, que métodos debemos redefinir y que métodos tenemos que utilizar. 

La clase encargada de realizar la carga en este caso tiene el nombre de ZRE00LOAD --> al final es una casa que deriva de la propia clase de listados REIS porque al final por mucha carga de datos que realicemos siempre se requerira una muestra del ALV resultante para información de los usuarios. 

# Redefiniciones de métodos

Para la ruta:
ZRE00LOAD --> Subpackages --> ZRE00LOADCN --> Dictionary Objects --> Class Library --> Classes --> ZRE_CL_LOAD_CONTRACT_REIS --> Methods --> Redefinitions 

Llegaremos a la lista de metodos que deberemos redefinir, estos són: 

* _ADD_LINE_TYPE
* _CREATE_OBJECT 
* _GET_ALV_LIST_FROM_LOG
* _INSERT_LOG_ITEM
* _SET_ALV_DATA

Iremos tratando uno a uno para ver su funcionamiento. 

## ADD_LINE_TYPE

No exporta nada, pero si que importa: 
* ID_LINETYPE ---- TYPE ---- ZZERELOADLINETYPE
* IS_DATA -------- TYPE ---- ANY 

Se compone de lineas de este tipo: 

     CASE id_linetype.
          WHEN '1'.  insert_line( EXPORTING is_data = is_data CHANGING ct_table = mt_general ).

Esta linea llama al metodo insert_line exportando el is_data y modificando una tabla, en este caso, **mt_general** sera la tabla que enviaremos al metodo. Esta tabla esta declarada en los atributos de **ZRE_CL_LOAD_CONTRACT_REIS** y es un TYPE TABLE OF de uan tabla custom.   

### Método insert_line

**PASO 1:** Este metodo empieza añadiendo una linea vacía a la tabla **ct_table** y se lo asigna a un field symbol llamado **<ls_table_line>**  

***

**PASO 2:** Se recuperan los tipos de estructura 

     lo_table_strudesc ?= cl_abap_typedescr=>describe_by_data( <ls_table_line> ).
     lt_table_components = lo_table_strudesc->components.

     lo_excel_strudesc ?= cl_abap_typedescr=>describe_by_data( is_data ).
     lt_excel_components = lo_excel_strudesc->components. 

Que estamos haciendo aquí ? 

En el primer caso hacemos el downcasting de algo abstracto --> **cl_abap_typedescr=>describe_by_data( <ls_table_line> )** 
a un objeto conocido **lo_table_strudesc**. La parte abstracta importa la linea vacía del paso 1. Recoge algún tipo de descripción. 
Después se mete unos componentes en una tabla local, haciendo uso del objeto recién creado con las descripciones. 

Para el segundo caso se replica exactamente lo mismo, pero en este caso no usaremos el FieldSymbol, en su lugar usaremos el is_data. 

***

**PASO 3:** Se recupera la información sobre el tipo de linea. Para esto se esta guardando en una estructura interna una linea de la tabla **zre_cl_zcreload** exportando un par de tipos 





