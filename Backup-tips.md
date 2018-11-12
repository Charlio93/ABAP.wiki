Añadir una transacción al menú de SAP :

	1- Vamos a la se43 
	2- Escogemos el menú donde queremos añadir la tx ( Por defecto el Y000 )
	3- Le damos a ampliar y en el Pop-up escogemos uno de los ID de ampliación
	4-  Nos vamos al directorio donde queremos añadir la tx
	5- Seleccionamos añadir entrada a nivel inferior
	6- Ponemos la descripción de la tx y a continuación la tx

Enviar un mensaje por SAPOffice:

METHOD send_mail.
    DATA: lt_body            TYPE soli_tab,
          lt_list_content    TYPE soli_tab,
          ld_structure_name  TYPE dd02l-tabname,
          lt_fieldcat        TYPE lvc_t_fcat,
          lt_output_settings TYPE cl_idgt_utility=>ty_t_column_setting.

    TRY.

        DATA(lo_send_request) = cl_bcs=>create_persistent( ).

        "Generamos el cuerpo del mensaje
        INSERT INITIAL LINE INTO TABLE lt_body ASSIGNING FIELD-SYMBOL(<ls_body>).
        <ls_body> = 'Ha finalizado la ejecución del listado de calendario de pago de comunidades.'(001).
        INSERT INITIAL LINE INTO TABLE lt_body ASSIGNING <ls_body>.
        <ls_body> = 'Accediendo a la ruta /usr/comunic/svh/ se procederá a la descarga del archivo adjunto'(002).

        "Preparamos el documento
        DATA(lo_document) = cl_document_bcs=>create_document( i_type    = 'HTM'
                                                              i_text    = lt_body
                                                              i_subject = CONV #(  'Comunidades: Calendario de pago'(003) ) ).

        lo_send_request->set_document( lo_document ).

        "Remitente y destinatario son el mismo usuario
        DATA(lo_sender) = cl_sapuser_bcs=>create( sy-uname ).
        lo_send_request->set_sender( EXPORTING i_sender = lo_sender ).
        lo_send_request->add_recipient( EXPORTING i_recipient = lo_sender i_express   = abap_true ).

        "Enviamos el mail
        lo_send_request->send( EXPORTING i_with_error_screen = abap_false
                               RECEIVING result              = DATA(lf_sent_to_all) ).

        COMMIT WORK.

      CATCH cx_bcs..

    ENDTRY.

  ENDMETHOD. 



Lanzamiento de jobs en fondo:

Siempre que queramos lanzar un proceso en fondo lo haremos mediante las siguientes sentencias. De esta manera podemos ejecutar largos procesos en segundoplano

* Open Job for Submit
    CLEAR:l_jobname.
    CONCATENATE sy-repid l_wrk_tzone INTO l_jobname.

    CALL FUNCTION 'JOB_OPEN'
      EXPORTING
        jobname  = l_jobname
      IMPORTING
        jobcount = l_jobcount.

    CLEAR:l_variant.
    CONCATENATE 'DISPATCH' l_wrk_tzone INTO l_variant SEPARATED BY '_'.

    SUBMIT zsvnr002
       USING SELECTION-SET l_variant
       USER sy-uname
       VIA JOB l_jobname NUMBER l_jobcount AND RETURN.
    IF sy-subrc <> 0.
*   Change request execution in batch could not be sent
      CALL FUNCTION 'BP_JOB_DELETE'
        EXPORTING
          forcedmode = 'X'
          jobcount   = l_jobcount
          jobname    = l_jobname
        EXCEPTIONS
          OTHERS     = 1.
    ELSE.
      CALL FUNCTION 'JOB_CLOSE'
        EXPORTING
          jobname      = l_jobname
          jobcount     = l_jobcount
          sdlstrtdt    = l_startdate_act_tzone
          sdlstrttm    = l_starttime_act_tzone
          targetserver = l_srvname.
      COMMIT WORK.
    ENDIF. 

Pasar variables de una clase a un report

En uno de los proyectos he tenido que pasar desde una clase una tabla a un report, que se llamaba a través de un submit para poder lanzar un job. La manera de pasar esa tabla es esta: 

 EXPORT list = ct_list TO MEMORY ID 'ZIDY'. 
 IMPORT list = ct_list FROM MEMORY ID 'ZIDY'. 

El export lo hacemos en la clase, el import en el report, el ID es cualquier nombre que nos venga en gana. Seria conveniente que list y ct_list sean iguales para el export y para el import para evitar incongruencias. 




Añadir nuevos campos en una pantalla de selección estándar: Tenemos que definir un grupo de funciones Z. Este grupo de funciones tendrá que tener una dynpro con sus pbo y sus pai. Esta dynpro será la que embediremos en la pantalla de selección del estándar. 

Después vincularemos la pantalla de selección estándar con nuestro GF Z. 



Generar un fichero de Excel

Tenemos que tener varias cosas en cuenta a la hora de generar un fichero Excel : 

	1- Lo lanzaremos de la siguiente forma 

      CALL FUNCTION 'GUI_DOWNLOAD'
        EXPORTING
          filename                = ld_filename
          filetype                = 'DAT'
        TABLES
          data_tab                = it_list
          fieldnames              = lt_cabecera
        EXCEPTIONS
          file_write_error        = 1
          no_batch                = 2
          gui_refuse_filetransfer = 3. 


Donde: 
     -     ld_filename es en la ruta completa del fichero incluida su ruta y su extensión
	- It_list es cualquier tabla que contenga los datos a descargar
	- Lt_cabecera  sera la cabecera del excel 

Como podemos generar la cabecera del excel? 

Siempre que los datos provengan de un listado ALV sera sencillo: 

Con esta función obtendremos los nombres de los campos y sus descripciones: 

  CALL FUNCTION 'REUSE_ALV_FIELDCATALOG_MERGE'
    EXPORTING
      i_program_name         = 'ZRE010241'
      i_structure_name       = 'ZEREIS_COMMUNITY_FEES_CF'
    CHANGING
      ct_fieldcat            = ls_fieldcat
    EXCEPTIONS
      inconsistent_interface = 1
      program_error          = 2
      OTHERS                 = 3. 


Solo tenemos que poner la estructura principal del ALV y el report que llama al REIS o al ALV. 
Como la tabla que devuelve la función contiene muchos campos y nosotros solo queremos las descripciones nos crearemos la siguiente estructura: 

TYPES:BEGIN OF excel_heading,
        text(20) TYPE c,
      END OF excel_heading. 

      lt_cabecera  TYPE TABLE OF excel_heading,
      ls_cabecera  TYPE excel_heading. 

Después rellenaremos la tabla. 

  LOOP AT ls_fieldcat INTO DATA(ls_fieldcat_aux).

    CLEAR: ls_cabecera.
    ls_cabecera-text = ls_fieldcat_aux-seltext_l.
    APPEND ls_cabecera TO lt_cabecera.

  ENDLOOP. 

Listo, ya tenemos la lt_cabecera lista para ser pasada al metodo de descarga del excel y que nos aparezca en el documento. 



Como partir un fichero en varios

DESCRIBE TABLE lt_list LINES DATA(ld_lines). 
LOOP AT lt_list INTO DATA(ls_list).
    
    APPEND ls_list TO it_list.
    IF sy-tabix EQ mc_split OR sy-tabix EQ ld_lines. " Si hemos alcanzado el último registro o el limite del split generamos fichero excel
      
		"Llamamos aquí a la funcion que genera un excel

    CLEAR it_list.
    ENDIF.
  ENDLOOP. 


El valor de mc_split determina cada cuantas lineas partimos el fichero 
El valor ld_lines controla que se genere el último documento correctamente aunque no se llegue al valor del split

Como conseguir los nombres de los campos de una estructura

  DATA: l_r_structdescr      TYPE REF TO cl_abap_structdescr,
        l_r_typedescr        TYPE REF TO cl_abap_typedescr.

  FIELD-SYMBOLS: <fs> TYPE abap_compdescr.

  l_r_structdescr ?= cl_abap_structdescr=>describe_by_data( ls_list ). 




El escaner de SAP 

RPR_ABAP_SOURCE_SCAN

Solo tenemos que poner un asterisco en el campo report y en string buscado, pues lo que buscamos basicamente

Como transponer una tabla

field-SYMBOLS <fs> TYPE any.
FIELD-SYMBOLS <comp> TYPE ANY.
 
ASSIGN wa_it2 to <fs>.    " target ITAB work area
 
loop at it1.
  ASSIGN COMPONENT sy-tabix of STRUCTURE <FS> to <comp>. 
  <comp> = it1-f1.
endloop .
append wa_it2 to it2.
UNASSIGN : <fs> , <comp> . 




Usar programas de la pila de ejecución 

En ocasiones puede interesarnos acceder a variables de programas que ya se han ejecutado, la manera de obtener el valor de estas variables que pertenecen a programas dentro de la pila, es la siguiente: 

    ASSIGN ('(SAPLREIS_GUI_CONTROLLER)GO_VIEW') TO <lo_view>. 

Donde SAPLREIS_GUI_CONTROLLER es el report 
Y GO_VIEW es el atributo del programa 
