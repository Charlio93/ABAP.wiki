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

Declaraciones top: 
   
    CONSTANTS: formname_top_of_page TYPE slis_formname VALUE 'TOP_OF_PAGE'.
    .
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






