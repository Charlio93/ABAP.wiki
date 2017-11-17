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

 


  








