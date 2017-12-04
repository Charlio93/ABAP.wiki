# Introducción

En esta sección trabajaré sobre la interfaz de SAP recreando un ejercicio real para añadir campos en una pestaña. Veremos que parte se solicita en el **DT** y el **DF** para entender mejor como funciona todo, y paso a paso veremos como añadir nuevos campos sin tocar prácticamente ninguna linea de código. 

# Diseño funcional

En el diseño funcional para el apartado de contratos, se dice:

1. **Las pestañas** que formarán la pantalla del contrato

2. Se solicita una **ampliación de campos en la pestaña "Datos generales"** y se adjunta una captura con los nuevos campos

3. Se especifican las **características de los campos** (nombre, descripción, si contiene lista de valores, si es obligatorio, si es modificable, el tipo de variable, la longitud, y si tiene lógica). 

4. Solicitud de **eliminación de una sección llamada "Contrato"** para los contratos de la clase _Z601_ y _Z602_

5. Para los campos que **SÍ** contienen lista de valores se definen los **valores que se podrán seleccionar** (recordatorio: estamos hablando de los valores discretos de los dominios). 

# Programación

A partir de estas premisas iremos modificando el programa para que se adapte a las nuevas solicitudes del diseño funcional. Iremos viendo paso a paso todo lo que hayq ue ir realizando parta completar las solicitudes del _DF_

## Creación de las tablas de valores discretos 

Se crearán **dos** tablas que estarán relacionados entre ellas por clave foránea una contiene simplemente los datos, la otra tendrá ademas el idioma especificado y una descripción. 
El motivo de hacer ambas tablas es simplemente para facilitar una traducción posterior mucho mas sencilla. 
A tener en cuenta: 

* Las tablas las podremos crear directamente desde la transacción **se11** 
* Genéricamente tendrán el prefijo de _**ZRE**_ según nuestro estándar
* La tabla que contiene la descripción terminará con la letra _**T**_
* Las descripciones deberán añadirse y deberán ser suficientemente claras
* Es importante añadir las claves que sean necesarias.
* Las tablas han de ser de tipo _**Custom**_ y modo _**Actualización permitida**_. 
* Cuando creemos la tabla que contiene la descripción, deberemos establecer la **clave foránea**. 
* En opciones técnicas añadir lo siguiente: 

     Clase de datos: APPL2
     Categ.tamaño: 0 
     Grabación en memoria intermedia activada: checked 
     Grabado completamente en MI: checked
     Grabar en el log modificaciones de datos: checked  


## Generar vistas de actualización

Una vez ya se han creado las tablas custom que contendrán los valores discretos de nuestros dominios, deberemos crear una vista de actualización para esas tablas para permitir que todos los usuarios puedan acceder a esas tablas y meter los valores discretos que ellos quieran. A tener en cuenta: 

* Estas vistas las crearemos desde la transacción _**se11**_ 
* Podemos nombrarlas como queramos pero es recomendable, que lo hagamos simplemente añadiéndole una **V** al final del prefijo, el prefijo quedaría como _**ZREV**_
* A la hora de crear la vista recordar crearla como **actualización** 
* En el apartado **"Cond.conexión"** añadir el nombre de la tabla a la que le queremos añadir la vista, luego deberemos asegurarnos de que se enlaza con la otra tabla y aparecen ambas. 
* En la pestaña **"cpo.vista"** tenemos que asegurarnos de que están todos los campo que queremos de ambas tablas! ojo no hara falta hacer una vista extra para la tabla de la descripción, bastará con añadir el campo a esta vista. 
* Guardar en un bloc de notas las vistas generadas, por si un caso las tuvieran que rellenar los funcionales. 
* Ir a _Utilidades > Generador actu tab_ y rellenar los campos de la siguiente manera: 
    
    Grupo autorizaciones: &NC&
    Grupo de funciones: (normalmente su prefijo suele ser ZREGF)
    Paquete (el que toque)
    Tipo actualización: un nivel 
    Nº imagen actu.: darle a sugerir pantallas 
    Rutina grabación: estándar 
    Darle a la "hojita" para guardar los cambios  


## Añadir los datos discretos 

Ahora simplemente tendremos que acceder desde la transacción **se16n** y poner las vistas que hemos generado, las ejecutaremos y añadiremos las entradas correspondientes. 
 
 
## Creación de los dominios

En la transacción _**se11**_ crearemos nuevos dominios. Deberemos tener en cuenta: 

* Utilizar nuestro estándar añadiendo el sufijo _**ZZD**_ a los dominios. 
* Momento de especificar el tipo y longitud de los campos tal y como se especifique en el _DF_
* Añadir la tabla de valores discretos que hemos creado anteriormente si lo requiere. 

## Elementos de datos 

Una vez tengamos los dominios podremos crear los elementos de datos, lo haremos des de la transacción **se11** en el apartado **"Tipo de datos"** y seleccionando después **"Elemento de datos"**. Tener en cuenta: 

* Vincular el elemento de dato con el dominio correspondiente. 
* Añadir las 4 denominaciones de campo, adaptando la descripción a los tamaños. 

## Campos

Una vez ya tengamos el dominio y los elementos de datos tendremos que añadirlos a la estructura en cuestión. Esta estructura debe ser conocida o aportada por nuestro superior. 
Para añadir estos campo podremos usar la transacción **se11** en el apartado **Tabla de base de datos**. A tener en cuenta: 

* Añadir el campo con el prefijo estándar **ZZ** 
* Asignar ese campo con su elemento de datos correspondiente. 
* En la pestaña "Verificar. entrada." deberemos añadir en el campo **Tab.verif** la tabla que contiene los valores discretos para ese campo, de lo contrario no obtendremos ayuda de busqueda. 

## Recacust 

Llegados a este punto podemos determinar que ya tenemos creado todo el esqueleto sobre el que montaremos la adición de los campos. A partir de ahora tendremos que trabajar con la transacción _**recacust**_. 
Esta transacción parece tener toda la información encapsulada de forma arbórea y de manera jerárquica de toda la implantación del programa para el cliente. Por ese motivo nosotros nos centraremos siempre en la sección "Contrato > Diálogo", pero evidentemente se trata de este caso particular. 


## Grupos de campos

Empezaremos por formar un grupo de campo, iremos a la ruta _“Contrato> Diálogo > Formato de pantalla > Grupos de campos > Grupos de campos”_ Donde crearemos dos entradas diferentes ya que claramente en la imagen aportado por el _**DF**_ se diferencian dos secciones, estudio de viabilidad y comercialización. A tener en cuenta: 

* En el directorio **Campos** añadiremos los campos que formaran este primer grupo. 
* En el directorio **Grupo de campos" no marcaremos ninguna casilla, pero si que le añadiremos un **modulo de funciones** en el campo _Mod.func.modif.cpo._


## Vistas

Generaremos vistas de estos campos des de la ruta _Contrato > Diálogo > Vistas_. A tener en cuenta: 

* En el directorio **Vistas** añadiremos las dos entradas de las dos vistas diferentes 
* En el directorio **Grupos de campos** añadiremos el grupo de campo qe hemos creado anteriormente, correspondiente con la vista. 
* En el directorio **Otras verificaciones** no sera necesario añadir nada. 

### Haciendo doble clic sobre nuestra vista recién creada añadiremos los siguiente

* Aplicación: REGC 
* Tipo de diferenciación: 0 
* Vista de entrada : checked 
* Vista diál: checked 
* Programa: (El nombre del programa que contiene nuestros grupos de funciones y nuestras dynpros)
* Nº Imagen: (se refiere al numero de pantalla) numero de pantalla de nuestras dynpros (aun no estan creadas, don't worry)
* Antes de salida: (modulo de funciones que ejerza como pbo, por ahora nos copiamos de los anteriores)
* Tras entrada: (modulo de funciones que ejerza como pai)
* Imagen de datos: cheked


## Creación del pbo y el pai 

Tal y como se a comentado antes por encima, deberemos crear des de la transacción **se80** dos módulos de funciones por cada sección que ejercerán de pbo y pai. Por ahora yo los he copiado de casos anteriores. 

A nivel de anécdota por ahora, los módulos pai y pbo llaman a dos funciones _REGC_GET_BUSOBJ_ y _API_RE_CN_GET_DETAIL_
y traban practicamente con 3 objetos, _lo-busobj_ , _ld-activity_ y _recn-contract-ci_. 

No hará falta hacer nada especial con estos módulos, ya los habíamos referenciado antes con las vistas creadas.

## Creación de las dynpros. 

Este apartado tampoco tiene mucho misterio. Simplemente en el grupo de funciones del programa con el que hemos estado trabajando añadiremos dos nuevas _screens_. Importante recordar que las vistas estaban vinculadas a los números de screen, por tanto hemos de ser coherentes en ambos lados. 
En el apartado pbo y pai dejaremos puesto el código: _MODULE pbo._ y _MODULE pai._ según nos convenga. 
Después solo tendremos que definir el layout, recordamos usando el botón rojo de la parte superior de la barra de herramientas y cojiendo como referencia la estructura padre que contiene los campos que hemos creado. 

Es importante fijarnos si nuestro grupo de funciones padre llamara a esa pantalla como una screen normal o una subscreen, porque deberemos tocar los atributos de la propia dynpro para adaptarlo a las necesidades del programa, en mi caso como esas dynpros están dentro de pestañas se trata de subscreen.  


## Secciones

Volvemos al recacust, a la ruta _Contrato > Diálogo > Secciones_ ,esta vez para definir las secciones. Lógicamente añadiremos una por cada grupo de campos que hemos creado antes. En el directorio vistas le añadiremos como posición en numero 100.000 y luego la vista a la que queremos hacer referencia. 

## Pantallas 

Toca definir que "cajitas" van a definir nuestra pantalla des de la ruta _Contrato > Diálogo >  Pantallas_. Tenemos que contemplar: 

* Creamos una nueva entrada y le damos doble clic, nos aseguramos que tenemos marcados _Imagen de datos_ , _BDT_ y _Normal_
* En el directorio Secciones añadiremos el nombre de las secciones que queremos que formen nuestra pantalla usando como posiciones valores como 100.000, 200.000 ... Las secciones añadir a veces serán del estándar otras veces serán las nuestras, evidentemente nosotros en medio añadiremos las que acabamos de crear, tal y como se vería en la imagen del _**DF**_
 
## Secuencia de pantallas

Dicho de otra forma el orden de las pestañas. Lo podremos modificar en la ruta _Contrato > Diálogo > Secuencias de Pantalla_

En esta secuencia, añadiremos nuestra pantalla recién creada, ojo, no estamos hablando de crear una nueva como hemos estado haciendo hasta ahora, sino que simplemente nos aseguraremos de que en la pestaña "Datos generales" tire ahora de nuestra pantalla recién creada en vez de la pantalla que había antes.


## Pruebas  

En este momento habremos acabado. Como se trataba de un contrato he utilizado al transacción del estándar de SAP _**recn**_  y he probado a guardar una modificación del contrato existente, y comprobando que se guardan los nuevos datos correctamente en la tabla. 


# Extras 

No siempre todo funciona y se adapta perfectamente a la primero justo con nuestras necesidades, en este apartado iré añadiendo conceptos de customización aleatorios que pueden solucionar ciertos problemas.


## Estatus del campo

En el recacust en la ruta _Contrato > Dialogo > Formato de pantalla > Grupos de campos > Status de campos_, nos aparecen tres estados, _Crear_ , _Modificar_ , _Visualizar_ que son los estados que nos ofrece SAP para los campos, haciendo doble clic en ellos podemos definir como se comportarán nuestros campos en cada uno de estos estados. 

Si nos pasara que algún campo en el estado de visualización es editable (algo que no tiene mucho sentido) podremos venir aquí y modificarlo para que esto no suceda


