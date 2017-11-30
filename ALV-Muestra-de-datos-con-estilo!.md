# Introducción ALV 

Las ALV son listas que nos ayudan a mostrar por pantalla de una manera agradable listas y tablas de nuestra bbdd.
Para ver su funcionamiento no solo trabajaremos con ALV, también se hará con las cabeceras y la obtención de datos.

## 1. Vamos a crear la tabla interna 

Evidentemente necesitaremos primero cargar una tabla para mostrar. 
Para ello necesitamos declarar una estructura o bien crearla en el diccionario; para este caso, utilizaremos una de diccionario: 

 DATA: gt_tab  TYPE TABLE OF ztab1402.

Ahora la cargamos de datos: 
    
    SELECT rk~vbeln rk~fkdat rk~fkart rk~waerk rk~vkorg rp~uepos rp~matnr rp~arktx rp~fkimg rp~vrkme rp~werks
    INTO CORRESPONDING FIELDS OF TABLE gt_tab
    FROM  vbrk AS rk
    INNER JOIN vbrp AS rp
    ON rk~vbeln EQ rp~vbeln
    WHERE rk~vbeln IN p_doc
    AND rk~fkdat IN p_date
    AND rk~vbtyp IN p_tfact
    AND rp~matnr  IN p_mat.

## Elemenos necesarios

Para mostrar un ALV en SAP necesitaremos antes declarar ciertas variables o estructuras, algunas serán opcionales, otras no.   

### La cabecera

Se trata de un elemento opcional, pero desde mi punto de vista fundamental ya que nos sirve para colocar un retulo sobre nuestro ALV cargado de información que puede serle muy útil a nuestro usuario. 
La cabecera la capturamos a través de un evento,por ello su preparación e implantación no son sencillas: 

**Declaraciones top:**
   
    TYPE-POOLS: slis.

    CONSTANTS: formname_top_of_page TYPE slis_formname VALUE 'TOP_OF_PAGE'.
    
    DATA: ti_evento   TYPE slis_t_event,
          ti_cabecera TYPE slis_t_listheader.

    DEFINE lineacab.
      hline-typ  = &1.
      hline-key  = &2.
      write &3 to texto.
      hline-info = texto.
      append hline to ti_cabecera.
      clear texto.
    END-OF-DEFINITION.

Se ha declarado:

* Una constante que tendrá el valor de _top-of-page_, llamada _formname-top-of-page_
* Unas estructuras de evento y de cabecera
* Una macro (elegancia para el código)

**Definición de la cabecera**

    FORM hacer_cabecera.
       DATA: hline     TYPE slis_listheader,
         texto(60) TYPE c.

       lineacab 'H' space 'Reporte de Facturas 2.0'.
       lineacab  'S' 'Fecha:' sy-datum.
       lineacab  'S' 'Usuario:' sy-uname.
       lineacab  'S' space space.
    ENDFORM.

Si nos fijamos en la declaración de variables podemos ver como no se usan en este fragmento de código pero necesitan ser declaradas debido a que si se usan en la macro a la que se esta llamando. 

**Dibujado de la cabecera**

    FORM top_of_page.
      CALL FUNCTION 'REUSE_ALV_COMMENTARY_WRITE'
        EXPORTING
          it_list_commentary = ti_cabecera.
    ENDFORM.

Esta función nos permite dibujar la cabecera, debemos pasarle la estructura de la cabecera ya formada. La formación de esa estructura se ha realizado en el fragmento de código anterior (el append se hace en la macro, ver macros en la pag. de programación)

**Preparacion de cabecera** 

    FORM eventos USING p_ti_evento TYPE slis_t_event.
       DATA: ls_event TYPE slis_alv_event.

       CALL FUNCTION 'REUSE_ALV_EVENTS_GET'
         EXPORTING
           i_list_type = 0
        IMPORTING
          et_events   = p_ti_evento.
       READ TABLE p_ti_evento WITH KEY name = slis_ev_top_of_page INTO ls_event.

       IF sy-subrc = 0.
         MOVE formname_top_of_page TO ls_event-form.
         APPEND ls_event TO p_ti_evento.
       ENDIF.
     ENDFORM.


### Catalogo: 

El catalogo es muy importante a la hora de formar un ALV, contiene la información vital de que cada campo que compondrá la la grid. Necesitaremos primero declarar la siguiente estructura: 

     alv_field TYPE slis_t_fieldcat_alv WITH HEADER LINE. 

Después procederemos a informar de cada campo de la siguiente manera: 

     alv_field-fieldname = 'VBELN'.                 ----> nombre del campo en cuestion 
     alv_field-seltext_l = 'Nro. Documento'.        ----> nombre del campo para el usuario
     alv_field-tabname   = 'GT_TAB'.                ----> nuestra tabla interna contenedora de los datos 
     APPEND alv_field.  CLEAR alv_field.            ----> relleno de la estructura que necesita la función del ALV


### La llamada a la función

Una vez tenemos la cabecera, el catalogo y la tabla construida tenemos los mínimos indispensables para mostrar el contenido como una lista de ALV

Lo vemos: 

     CALL FUNCTION 'REUSE_ALV_GRID_DISPLAY'
         EXPORTING
           i_callback_program       = sy-repid                 ----> Variable que contiene el id de nuestro report
           it_fieldcat              = alv_field[]              ----> Nuestro catalogo          
           it_events                = ti_evento[]              ----> Nuestro evento con la cabecera adjunta 
        TABLES
           t_outtab                 = gt_tab.                  ----> Nuestra tabla interna llena


Con esto seria suficiente para mostrar los datos de **gt-tab** al modo ALV 

## Funcionalidades extras 

Los ALV tienen una infinidad de posibilidades para modificar su visibilidad o adaptar-se a las necesidades de cada momento. Hasta ahora solo hemos visto la parte mas sencilla de mostrar el ALV pero existen muchas mas posibilidades de personalización que veremos a continuación 


### Layout

Con esta característica podemos definir el aspecto que tendrá el ALV (tamaño de celdas, colores...). 
Primero necesitamos declarar la estructura: 

    DATA: alv_layout TYPE slis_layout_alv. 

Esta estructura contiene un amplia variedad de campos que modificarán diferentes aspectos de nuestra grid. Vemos algunos ejemplos: 

      alv_layout-zebra             = 'X'.     ----> Nos aplica un color diferente para las lineas impares
      alv_layout-colwidth_optimize = 'X'.     ----> Ajusta el tamaño de las columnas al texto

Con modificar el valor de los diferentes campos sera suficiente. Después deberemos pasar-le a la función del ALV nuestra tabla con la información de nuestro layout modificada, añadiremos pues en el **EXPORTING**  de la función la sentencia: 

      is_layout = alv_layout


### Catálogos automáticos

Existe una función que nos genera de manera automática los catálogos pero no suele ser muy recomendable ya que tiene mucha limitación ya que declarado de manera manual puedes personalizar cada celda con sus propias características. 
Además esta pensado para generar este catalogo haciendo un _merge_ de dos consultas, de manera que esa función habitualmente veremos que se llama dos veces. 

Para declarar la función lo haremos así: 
     
      DATA: lt_fcat TYPE slis_t_fieldcat_alv.
      CALL FUNCTION 'REUSE_ALV_FIELDCATALOG_MERGE'
        EXPORTING
          i_program_name     = sy-repid       ---->  Numero del report 
          i_internal_tabname = 'GT_TABP'      ---->  Nuestra tabla interna llena de datos
          i_inclname         = 'ZTAB1302'     ---->  La estructura de la tabla (DEBE ESTAR EN EL DICCIONARIO)
       CHANGING
          ct_fieldcat        = lt_fcat.       ----> La estructura que necesitara la función para montar la grid de ALV 



De esta manera cuando queramso allamar a al función del ALV tendremos nuestro catalogo auto-generado en _lf-cat_

### Listas 

Las ALV no solo pueden visualizarse como un GRID, también se pueden ver como una lista. El funcionamiento es exactamente el mismo, tan solo cambia la función: 

     CALL FUNCTION 'REUSE_ALV_LIST_DISPLAY'

### Guardados de Layout (Variantes) 

Es posible configurar el layout de los ALV y guardarlos para poder mantener ese modo de visualización. Para ello deberemos llamar a una función: 

     DATA: wa_variant TYPE disvariant,
           wa_variant1 TYPE disvariant.
     FORM variantes.
       DATA: lv_exit(1) TYPE c. "ALV exit
       wa_variant-report = sy-repid.
       wa_variant-variant = p_vari.         ---> p_varid es nuesro parametro de la pantalla de selección

     CALL FUNCTION 'REUSE_ALV_VARIANT_F4'
        EXPORTING
          is_variant = wa_variant         ----> Pasamos el variante relleno 
          i_save     = 'X'
        IMPORTING
        e_exit     = lv_exit
        es_variant = wa_variant1.        ---> Obenemos el variante modificado por la función lista para entregar al ALV
  
    p_vari = wa_variant1-variant.
    ENDFORM.

Después de esto deberemos añadir a la función del ALV las sigueintes sentencias:

      i_save                   = 'X'
      is_variant               = wa_variant1 

También nuestro flujo principal de aplicación deberá tener estos eventos: 

      AT SELECTION-SCREEN ON VALUE-REQUEST FOR p_vari.
         PERFORM variantes.
      END-OF-SELECTION.
         CLEAR wa_variant1.
         wa_variant1-report   = sy-repid.
         wa_variant1-variant  = p_vari.
         wa_variant1-username = sy-uname.

Y en la pantalla de selcción: 

     PARAMETERS p_vari TYPE SLIS_VARI. 

Como resultado en nuestro report tendremos la posibilidad de seleccionar un layout guardado y usarlo, y siempre que entremos en el modo ejecución podremos crear nuevos layouts. 


### Hotspot

Los **hotspot** son hipervínculos que podemos añadir a los campos de las tablas, normalmente se suelen utilizar para permitir al usuario que navegue a los detalles del campo seleccionado. 

En la declaración del catalogo podemos añadir la sentencia: 

     alv_field-hotspot = 'X'. 

En el campo que queramos convertir en hotspot. Después declararemos la función que queramos que se ejecute al pulsar el campo en cuestión, veamos un ejemplo: 

     FORM user_command USING r_ucomm TYPE sy-ucomm selfield TYPE slis_selfield.
       IF selfield-fieldname EQ 'EBELN'. 
         SET PARAMETER ID 'BES' FIELD selfield-value.
         CALL TRANSACTION 'ME23N' AND SKIP FIRST SCREEN.
       ENDIF.
     ENDFORM.

Con esta sub-rutina nos guardamos el nombre del campo que hemos seleccionado en _BES_ y llamamos a una transacción que nos mostrara el detalle de esta celda. 

Para capturar el evento, tendremos que añadir en el campo **EXPORTING** la siguiente sentencia: 

       i_callback_user_command = 'USER_COMMAND'

Donde _USER-COMMAND_ es el nombre de la sub-rutina que hará de _trigger_. 


### ALV compuestos

Los ALV son capaces de mostrar información de forma jerárquica a partir de dos o mas consultas. Por ejemplo, si en una tabla guardamos nombres de autores y en otra todos los libros de varios autores; haciendo un ALV jerarquico podriamos mostrar cada linea de la tabla de autores como una cabecera para los libros que ha escrito.

Para llevar a cabo esta funcionalidad bastara con llamar la función adecuada: 

     CALL FUNCTION 'REUSE_ALV_HIERSEQ_LIST_DISPLAY'
        EXPORTING
          i_callback_program      = repid
          is_layout               = alv_layout
          it_fieldcat             = lt_fcat " catalogo
          it_events               = ti_evento[] " evento que controla la cabecera
          i_tabname_header        = c_vbrk " Constante con valor de mi estructura representa slis_tabname
          i_tabname_item          = c_vbrp " Constate 2 
          i_structure_name_header = 'ZTAB1302' "estructura
          i_structure_name_item   = 'ZTAB13021' "estructura 2
          is_keyinfo              = w_keyinfo "TYPE slis_keyinfo_alv.
        TABLES
           t_outtab_header         = gt_tabp " tablas internas
           t_outtab_item           = gt_tabh 
 

# Modo de trabajo actual

Actualmente no se utilizan las funciones para mostrar los alv. En su lugar se llaman a diferentes clases. 
De las diversas clases que ofrecen esa posibilidad, yo prefiero la **cl_gui_alv_grid**. Una buena alternativa a esta clase, sobre todo para dejar constancia de su existencia es **cl_salv_table**. 

## Trabajamos con cl_gui_alv_grid

Esta clase tiene un método estático **set_table_for_first_display** que necesitara que le exportemos la estructura de la tabla que queremos mostrar y le dejamos que modifique (changing) nuestra tabla interna con los datos rellenados. 

Ademas durante la instancia deberemos indicarle el custom control (el contenedor donde ira este alv). Lo vemos: 

     CREATE OBJECT go_alv EXPORTING i_parent = go_container 

Donde go_container es una instancia de la clase cl_gui_custom_container. Que representa el contenedor donde se ubicara mi alv. 

Con esto sera suficiente para mostrar nuestro alv.
Añadir que tenemos que tener en cuenta que las dynpros estan en un bucle entre el pbo y el pai, por lo que si nuestro alv lo pintamos en el pbo estará continuamente pintándose, ya que continuamente la dynpro ira saltando de los módulos pbo a los pai, por tanto deberemos añadir la condición siguiente: 

     IF go_alv IS NOT BOUND. 
        go_alv->set_table_for_first_display().
     ELSE.
        go_alv->refresh_table_display(). 






 















  








