# Tips y consejos 

En esta sección se pretende recopilar una serie de consejos o menares de proceder para algunas situaciones con el objetivo de consolidar una manera sólida y estable de trabajar así como una guía de referencia para recordar procedimientos o pequeños trucos de programación en ABAP para nuestra manera de trabajar.

## Indice  
1. Leer una única libia de una tabla
2. CRUD Base de datos 
3. Mostrar datos (Listados Reis)
4. Modificar valores de listbox y hacer saltar el pai en momentos que nos interese 
5. Los ALV para los reports 
6. Ayuda de búsqueda 
7. Cambiar el texto de ayuda o F1
8. Llamada a pantallas 
9. Smartforms 
10. Activación de ordenes de transporte 
11. Actividades (Crear, modificar, visualizar ...)
12. Mensajes como sacarlos correctamente por pantalla 

## Descripciones 

### 1. Leer una única libia de una tabla
  Existe una función llamada ZRE_ZBDFRAMEWORK_WIZARD_START
  que nos permite obtener una clase personalizada que nos 
  dara una row de datos a partir de una clave. 

### 2. CRUD Base de datos   
  Para el manejo de las CRUD de las bbdd se crea siempre un grupo de funciones
  que ya se ha implementado muchas veces, sera cuestion de copy paste 
  y substituir todos los valores vinculados a la tabla por la tabla 
  que queramos tratar. 
  
  Para encontrar el grupo de funciones en la se80 podremos escribir ZREBCGF_*_UPD
  y cojeremos cualquiera de esos lo copiaremos y lo adaptaremos. 
  
  Como resultado a nivel de codigo nosotros simplemente tendremos que darle valor 
  a una estructura interna de nuestra tabla y se la pasaremos a la funcion 
  ******UPD_S junto con una letra que indica la operación que queremos hacer 
  (I --> Insert 
   U --> Update
   ....)
  
  Es importante tener en cuenta que a la hora de crear este tipo de grupo de funciones tenemos que adaptarla a nuestra 
  tabla. 
     1- Cambiando los parámetros de entrada y salida.
     2- Modificando el top también con los datos de nuestra tabla. 
     3- Tenemos que generar una estrucutra con el mismo nombre pero añadiendo el sufijo "_KZ"
     4- También tendremos que hacxer el tipo tabla de la estructura "KZ" 

Para hacer la estrucutra zk añadiremos el campo kz y haremos un include nuestra estrucutra, de esta manera podemos indicar al grupo de funciones que operación queremos hacer para cada linea. 
  
### 3. Mostrar datos (Listados Reis) 
  Mostreo de datos: Por lo visto para mostrar los grid alv, se hace con listados reis. 
  Estos listados pueden encontrarse declarados en la sección "Zrecacust- report del sistema..." 
  Para crearlas necesitaremso uan estructura de la tabla a mostrar, crear un report y crear una 
  nueva clase que herede los metodos de 
  
### 4. Modificar valores de listbox y hacer saltar el pai en momentos que nos interese
   Para modificar los valores de un listbox en función de otro: En la lista de elementos de la 
   Dynpro, en la pestanya grupo de modificaciones campo codigo fuente podemos poner la palabra 
   "TEST", esto hara que el modulo de pai salte en el momento que nosotros modificamos el valor
   del listbox. 
   Gracias a esto podremos generar un modulo pai personalizado para ese campo. 
   Para modificar sus valores, bastara con declarar lo siguiente: 
   
   TYPE-POOLS: vrm.
   name       TYPE vrm_id, --> nombre del campo
   list       TYPE vrm_values, --> lista de pareja de datos 
   value      LIKE LINE OF list. --> linea de datos (contiene key y text)
   
   name = 'ddddd' --> nombre del listbox 
   
   LOOP 
	value-key = loquesea
	value-text = loquesea_2 
	APPEND value to list 
   ENDLOOP 
   
   finalmente llamamaos a la funcion que rellena el listbox 
   
    CALL FUNCTION 'VRM_SET_VALUES'
    EXPORTING
      id     = name
      values = list.
     
### 5. Los ALV para los reports   
 Recordamos como hacer alv para los reports: IMPORTANTISIMO, CREAR LA ESTRUCTURA EN EL DICCIONARIO


	FORM show_data.

	  DATA it_fieldcat TYPE lvc_t_fcat.

	  CALL FUNCTION 'LVC_FIELDCATALOG_MERGE'
		EXPORTING
		  i_structure_name   = 'ZERESTATUS01'
		  i_bypassing_buffer = 'X'
		  i_internal_tabname = 'GT_ESTADOS_ALV'
		CHANGING
		  ct_fieldcat        = it_fieldcat.

	  CALL FUNCTION 'REUSE_ALV_GRID_DISPLAY_LVC'
		EXPORTING
		  i_bypassing_buffer = 'X'
		  i_structure_name   = 'ZERESTATUS01'
		  it_fieldcat_lvc    = it_fieldcat
		TABLES
		  t_outtab           = gt_estados_alv.

	ENDFORM.

### 6. Ayuda de búsqueda  	
  Ayuda de busqueda: Cuando tenemos un campo que pertenece a un dominio que contiene una tabla de valores
  discretos y no sale la ayuda de busqueda, podemos usar la sentencia: 
  
  MATCHCODE OBJECT zhrfstatgroup.	
 
  Donde "zhrfstatgroup" ha de ser uan ayuda de busqueda creada en el diccionario
  Un ejemplo de su contexto es el siguiente :
  
  SELECT-OPTIONS: s_est FOR ztrfstatushdr-status_group MATCHCODE OBJECT zhrfstatgroup.
  
### 7. Cambiar el texto de ayuda o F1   
  Para cambiar el texto de ayuda bastara con ir a la se11, y luego ir a "Pasar a --> Documentación --> Modificar" 

### 8. Llamada a pantallas
   Llamada de pantallas: En reports normales podemos preparar diversas pantallas con sus respectivas secciones 
   de selección. Pongamso por caso que necesitamos consultar sobre dos tablas diferentes y queremos que 
   a selección del usuario se muestre una pantalla de selección otra. Haremos lo siguiente: 
   
   SELECTION-SCREEN BEGIN OF SCREEN 100 
   ....
   SELECTION-SCREEN BEGIN OF SCREEN 200
   ...
   
   Despues a nivel de codigo bastara con llamar a la pantalla que queramos 
   
   CALL SCREEN 100 
		o
   CALL SCREEN 200 
   
### 9. Smartforms  
   Funcionamiento de los Smartforms: 
   
   Recordamos que para poder utilizar una variable tiene que estar declarada en la Inicialización 
   como parametro de entrada y/o salida

   Las subrutinas no se declaran en la pestaña de Inicialización, tienen una pestaña dedicada 
   Todas las variables que se quieran usar en el Smartform deben estar declaradas en Global Data 
   Las variables deben estar rodeades de "&" y se declaran pulsando un boton en los campos de texto 
	
### 10. Activación de ordenes de transporte      
   Si nos crean una orden de transporte y no nos funciona para nuestro usuario, podemos ir a la transaccion se09
   alli pulsando F6 o haciendo clic derecho, añadir empleado, con añadir nuestro usuario sera suficiente 
   para generarnos una tarea y asi estar asignados a la orden de transporte creada 
	
### 11. Actividades (Crear, modificar, visualizar ...)    
  Actividades: Para saber en cualquier momento del programa si estamos en modo visualizar o actualizar lo podemos 
  comprobar 
  de la siguiente manera: 
      gd_activity = reca1_activity-*cualquier-actividad*

### 12. Mensajes como sacarlos correctamente por pantalla 	
   Mensajes: Los mensajes para la mayoria de proyectos no se sacan de una manera trivial, debemos hacer algunas cosas
   Para empezar iremos a al se91 y en la clase que queramos añadiremos los textos de los mensajes como nuevas entradas.
	
   Despues llamaremos al metodo add_message_list, este metodo pone nuestro mensaje en una tabla que contiene todos los 
   mensajes de esa dynpro, esto nos facilita informar varios mensajes de error a la vez. 
   La implementación de este metodo tiene esta pinta: 
	
	CALL METHOD add_message_list
          EXPORTING
            io_object        = io_object              --> objeto actual (siempre lo tenemos en contexto)
            id_msgty         = 'E'                    --> el tipo de mensaje (en este caso 'E' de error)
            id_msgid         = 'ZRE001'               --> La clase del mensaje 
            id_detlevel      = '1'                    --> 
            id_msgno         = '839'
            id_tabname       = 'REBD_OBJ_ASSIGN_S'    --> Nombre de la tabla de la pestaña (esto sirve para poner la indicacion de error en la pestaña, como se trata de un error pondra una bolita roja)
            id_fieldname     = 'OBJASS_INDEX'         --> Campo de la tabla de la pestaña de la dynpro 
          IMPORTING
            es_message       = ls_message             --> Nuestro mensaje formatado 
          EXCEPTIONS
            disabled_message = 1
            OTHERS           = 2.
        IF sy-subrc EQ 0.
          APPEND ls_message TO ct_message.            --> Lo ponemos en la cola de mensajes que se lanzaran si se cumplen las condiciones 
        ENDIF.
	
	
   Comentar que para saber sacar el id_tabname con darle al F1 sobre la pestaña que queremos marcar, le damos al martillo y en la sección 
   "Denominiación campo para bach imput" en "Campo dynpro" nos sale la tabla para el "id_tabname" y el campo para el "id_fieldname"
	
   Por ultimo comentar que si nuestro mensaje contiene las variables de tipo '&' hay que pasarselas a la llamada del metodo informando los campos 
    id_msgv1, id_msgv2...	
	
   


  


 

 