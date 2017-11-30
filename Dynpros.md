Las dynpros nos permiten generar programas dinámicos donde podemos establecer una conversación con el usuario. Es posible realizar estas dynpros de diversas maneras, la que yo utilizaré consiste en crear un grupo de funciones. 

1. Empezaremos generando nuestro grupo de funciones desde la transacción se80. Lo podemos llamar ZFGFOR
2. Generaremos un ejecutable llamándolo ZFM_FOR_EXECUTE, si lo hemos hecho bien no saltara un alert de SAP diciendonos que ese modulo de funciones esta reservado, le daremos a sí y esto nos generara nuestro ejecutable de nuestro grupo de funciones
3. Se nos habra declarado un top y otro modulo extra. En el top podremos declarar nuestra variables y en el modulo EXECUTE podremos rellenar de datos las tablas internas que necesitemos. 

Una vez hecho tendremos lista la base para generar las dynpros. 

## Creación de las dynpros

Bastara con darle click derecho sobre nuestro grupo de funciones y crear una screen. Automaticamente se nos generará una pantalla con dos modulos comentados, al descomentarlos obtendremos los famosos modulos pbo y pai. Los vemos. 

## Proces before output (PBO)

Este modulo se ejecutara siempre antes de pintar la pantalla de la dynpro. Cuando lo generemos veremos dos entradas comentadas: 

* SET PF-STATUS 'status01'. --> este objeto status01 define la botonera que aprecerea en la pantalla, doble click sobre el nombre entre comillas simples para crearlo. 
* SET TITLEBAR 'title01'. --> Definira el titulo de la pantalla para el usuario. 

Ademas todo el código que añadamos aquí se ejecutara antes de pintarse la dynpro. 

### Proces After Input (PAI)

Por otra banda en este modulo ejecutaremos todo lo que queramos que se ejecute después de mostrar la pantalla. Normalmente en este modulo escucharemos la variable **sy-ucomm**, variable de sistema que contiene el nombre del ultimo botón que ha pulsado el usuario y en función de esta variable ejecutaremos unas acciones o otras. 

**DATO IMPORTANTE** los modulos pbo y pai estan continuamente en bucle si no le damos algun tipo de salida en el pbo, nos encontraremos en un bucle continuo del que no podremos salir por metodos normales. De manera que si no configuramos al botonera para salir, deberemos siempre incluir la sentencia: 

    LEAVE TO SCREEN 0. 

De esta manera evitaremos este error de bucle infinito. 

## Modulo de funcion execute. 

Este modulo puede contener parámetros de export y de import. si trabajamos con parámetros de import antes de verse la dynpro nos pedirá que le entremos esos datos, parecido a la clásica pantalla de selección de los reports. 

## Screens 

Cuando estamos dentro del codigo de una screen tenemos un botón muy importante llamado **Layout** si lo seleccionamos entraremos en el editor de pantallas propio de sap donde podremos configurar nuestra pantalla, añadiendo campos botones, cajas, contenedores... 

Añadir finalmente que el comando sy-ucomm del que hemos hablado lo tendremos que declarar en top, pero también deberá aparecer con el mismo nombre en el **Element-list** de la pantalla en cuestión. De hecho en ese apartado a aparecen todos los elementos que hemos declarado en el layout.