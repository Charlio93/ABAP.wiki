# Introducción 

Esta página pretende recopilar toda la información y pasos a seguir para realizar un programa de carga de manera genérica. 
La carga que prepararé para este caso es de unidades económicas. 

# Bases

Primero deberemos hacerno con la base del programa de carga. Se trata de un programa que se ha ido creando por parte de los programadores y que han ido ampliando con el tiempo. lo podemos buscar en la se80 apartado de **paquetes** con el nombre de **ZRE00LOAD** 

## Nuestro paquete 

Ahora empezaremos adaptando nuestro programa de carga, para ello nos crearemos un nuevo paquete en el directorio **Paquetes inf.** en mi caso lo he llamado ZRE00LOADBE. 

Para nuestro paquete iremos añadiendo una serie de subdirectorios: 

* Objetos de diccionario: con las tablas, estructuras y demas 
* Biblioteca de clases: nuestras clases personalizadas 
* Grupos de funciones

## Objetos de diccionario 

### Estructuras 

Empezaremos creando las estructuras que recibirán los datos. Cada estructura representara una pestaña en el documento excel que vamos a cargar y cada campo de la estructura represente cada campo del excel 

    Debe respetarse el orden de los campos que figura en el excel cuando construyamos nuestra estructura, y evidentemente 
    los tipos de los campos de nuestro estructura deben adecuarse a los datos que se van a recibir (ejemplo para el campo 
    fecha valida, en nuestra estructura tendremos que declarar un tipo DATS)

Para crear las estructuras deberemos considerar ciertos aspectos. 

**Grupo key** --> Todas las estructuras deberían tener un include que pertenezca al grupo key con el código de la pestaña (un nº que va del 1 a la pestaña "n") y un id externo del objeto en cuestión (para mi caso UE)

**Estructura general** --> Tendremso una estructura madre con los ficheros maestros llamada general, estará compuesta por el include de grupo key y por otra estructura que normalmente acabara por **_tab** con el resto de datos que no formen la key, los meteremos en un grupo llamado **tab**

**Estructura del alv** --> esta estructura deberá terminar por **..._l** esta estrucutra se compondrá del **tab** que hemos utilizado para el general pero con un include del grupo key diferente, ya que para este caso las keys serán un ID i un Icon-status. 

**Estructura del log** --> crearemos una estrucutura que terminara con **_KZ** que representa la estrucutra de la tabla log, todabia no la hemos creado, lo haremos a continuación. Además ha de contener el campo **KZ** del tipo de elemento **CDCHNGIND** que nos servirá para mandar una petición de update, más adelante lo vemos. 


### Tablas

Como hemos comentado deberemos crear una tabla de log. Crear esta tabla es muy sencillo bastara con añadir lo siguiente: 
* El campo mandante como clave 
* Include de **ZERELOADLOGITEM_KEY** compuesto por un logid y un logpos (temas internos de log)
* Campo de ID del elemento de datos **ZZERELOADID**
* Include de la estrucutra del grupo TAB 

### Tipos de tablas 

Tenemos que hacer un par de tipos de tabla. Uno de ellos sera tipo de tabla de la tabla que hemos creado en el paso anterior. El otro tipo de tabla tendrá de nuevo la finalización de **.._KZ** y sera el mismo tipo de tabla con la diferéncia que esta tendra añadido el campo KZ al final. 


## Biblioteca de clases 

Una vez ya tenemos las estructuras continuamos con las clases, empezaremos por crear la clase de lectura para la tabla del log. Mirar TIP 1 (https://github.com/Charlio93/ABAP/wiki/Tips)

Después crearemos una clase que herede de **ZRE_CL_LOAD_REIS** esta clase es muy importante porque se encargará de hacer todo el mapeo y rellenar los datos de los sucesos en nuestra tabla de log. En esta clase deberemos definir entradas como estas en la private section: 

 DATA:
    mt_additional_text TYPE TABLE OF **zereload_be_additional_text**.

Donde el campo en negrita representa una de las estructuras que hemos diseñado (recordamos, las pestañas del excel).
Definiremos de esta manera todas nuestras estructuras.   

Además de esta clase tendremos que redefinir estos 5 métodos: 

* _ADD_LINE_TYPE 
* _CREATE_OBJECT
* _GET_ALV_LIST_FROM_LOG
* _INSERT_LOG_ITEM
* _SET_ALV_DATA

Los iremos viendo paso a paso para saber que tenemos que hacer: 

### ADD_LINE_TYPE
   
CASE id_linetype.
  WHEN '1'. insert_line( EXPORTING is_data = is_data CHANGING ct_table = **mt_general**        ).
  WHEN '2'. insert_line( EXPORTING is_data = is_data CHANGING ct_table = **mt_user_status**    ).
  WHEN '3'. insert_line( EXPORTING is_data = is_data CHANGING ct_table = **mt_promotions**     ).
   
Esta redefinición es muy sencilla bastara con substituir los campos en negrita por nuestros tipos de tabla creados en las sección privada de nuestra clase 

### CREATE_OBJECT

Este metodo dependerá mucho del objeto que queramos cargar en mi caso se trata de una UE y por tanto con llamar a la función **BAPI_RE_BE_CREATE** será suficiente, pero hay proyectos de carga determinados que pueden requerir mucho mas trabajo en este sección.  

### GET_ALV_LIST_FROM_LOG

DATA: lt_logtab TYPE mtype_t_log,
ls_logtab TYPE mtype_s_log.

FIELD-SYMBOLS: <lt_tab> TYPE mtype_t_alv,
<ls_tab> TYPE mtype_s_alv.

" Hacemos la asignacion a la tabla ALV
 ASSIGN mr_list->* TO <lt_tab>.

" Recuperamos todos los registros del log de ejecucion
TRY.
 zrebccl_ztreloadlogbe_read=>get_list( EXPORTING id_logid = md_log
 IMPORTING et_list  = lt_logtab ).
CATCH cx_c2s_data_not_found .
ENDTRY.

" Por cada registro recuperamos la informacion del ALV
LOOP AT lt_logtab INTO ls_logtab.
 INSERT INITIAL LINE INTO TABLE <lt_tab> ASSIGNING <ls_tab>.
 <ls_tab>-tab = ls_logtab-tab.
 <ls_tab>-id  = ls_logtab-id.
ENDLOOP.


Para este caso bastara con cambiar todas las referencias a tablas y estructuras para adaptarlo a nuestro caso particular.
 
### INSERT_LOG_ITEM

 DATA: ls_log TYPE ztreloadlogbe.

 FIELD-SYMBOLS: <lt_tab> TYPE mtype_t_alv,
 <ls_tab> TYPE mtype_s_alv.

" Insertamos una linea en la tabla del log
 ASSIGN mr_list->* TO <lt_tab>.
 IF <lt_tab> IS ASSIGNED.
  READ TABLE <lt_tab> ASSIGNING <ls_tab> WITH KEY id = id_id.
  IF <ls_tab> IS ASSIGNED.
   ls_log-key = is_key.
   ls_log-id  = id_id.
   ls_log-tab = <ls_tab>-tab.
  ENDIF.
 ENDIF.

" Lo insertamos en la tabla de BBDD

CALL FUNCTION 'Z_RELOAD_ZTRELOADLOGBE_UPD_S'
EXPORTING
 is_data      = ls_log
 id_operation = reca0_operation-insert
EXCEPTIONS
  OTHERS       = 3.

Momento de hacer el update llamando a la clase que habiamso creado con el wizzard siguiendo los paso del TIP 1 para hacer un update. Igual que antes adaptar a nuestro caso modificando nombres de tablas y estructuras. 


### SET_ALV_DATA


DATA: ls_list    TYPE mtype_s_line,
ls_general LIKE LINE OF mt_general.

FIELD-SYMBOLS: <lt_data> TYPE ANY TABLE,
<ls_data> TYPE mtype_s_alv.

" Hacemos la asignacion a la tabla de datos generales
  ASSIGN mr_list->* TO <lt_data>.

" Recuperamos registro a registro
  LOOP AT mt_list INTO ls_list.

  READ TABLE mt_general INTO ls_general WITH KEY zzidext = ls_list-id.
  INSERT INITIAL LINE INTO TABLE <lt_data> ASSIGNING <ls_data>.

  IF <ls_data> IS ASSIGNED.
  <ls_data>-id  = ls_general-zzidext.
  <ls_data>-tab = ls_general-tab.
  ENDIF.
ENDLOOP.


Lo mismo que los dos metodos anteriores, adaptamos y listo. 


# Configuraciones 

Una vez hemos terminado todas estas declaraciones pasaremos al **zrecacust** 
Como hemos tratando con un listado REIS podemos empezar añadiendo los parametros necesarios para que funcione en la ruta:
 
      Sistema de información --> Reports del sistema de información

Después prepararemos el motor de carga, para ello iremos a la ruta: 

      Herramientas--> Motor de carga --> Definir programas de carga

En esta sección deberemos informar: 

* Clases de programa de carga: Es fácil, solo tenemos que replicar ejemplos anteriores 

* Parametrización de datos de programa: Hay que poner especial atención en esta parte pues deberemos informar una a una los nombres de las pestañas exactamente igual como aparecen en el excel (mayúsculas, minúsculas y acentos) y mismo orden, además deberemos ser coherentes con los números que pusimos en el metodo redefinido _ADD_LINE_TYPE. 
Por último **deberemos marcar** el checkbox **D.General.** ese y solo ese y ha de corresponder a la pestaña que contiene precisamente los datos generales. 

## Test 

Una vez hayamos realizado todos estos pasos quedará probarlo. Utilizaremos la transacción **ZRELOAD** que nos dejara escoger un tipo de carga y un fichero para subir. 

## Conclusiones

Es probable que la primera vez que hagamos la prueba salten infinidad de errores de compatibilidad, en ocasiones el programa espera recibir los datos de una manera y en el fichero están informados de otro, esto ya es cosa nuestra asegurarnos de preparar el programa navegando por los errores intentando corregir el código o bien el fichero para poder hacer las cargas 
 