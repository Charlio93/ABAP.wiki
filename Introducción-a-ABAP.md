La estructura de ABAP funciona por el sistema tradicional por capas.
Siempre que logueemos accedemos a un mandante particular que tiene el mismo workbench del entorno al que pertenece pero los registros de las tablas varían para cada uno.

En la interficie principal tenemos la opcion de acceder a diferentes transacciones. 
Existen 4 maneras de acceder a estas transacciones 
		
		/h --> modo debugger 
		/o --> Abrimos una transacción en segundo plano 
		/n --> apertura de la transacción sobre el nodo actual (o sobre el plano actual)
		/i --> cerramos el nodo indicado 
		
		(*Estamos hablando de preijos de la busqueda de las transacciones)

Ejemplos de transacciones comunes: 

	se80 --> busqueda avanzada de programas instalados (Considerado el navegador de abap)
	se38 --> Permite acceder al código y crear nuevos programas  

Entendemos pues por transacciones como el link entre usuario o manager y el programa resultante, donde cada 
transacción puede tener un programa vinculado y un programa puede estar vinculado a varias transacciones 

    Todos nuestros programas deben empezar por la letra "Z" que hará referencia a los programas 
    con el namespace reservado a lo custom (todos aquellos programas que **no** vienen de serie en SAP)

El diccionario de abap: (se11) corresponde a la administracion de todas las definiciones de datos
existentes en el sistema sap (incluye las propias y las custom)

Mediante el diccionario podemos crear, modificar, y visualizar la estructura y datos tecnicos de todas las
tablas pertenecientes a la bbdd del sistema 
