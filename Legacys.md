# Introducción

Los legacys son por excelencia los programas de carga de datos masivos para SAP. 
Hay varias maneras de cargar estos datos, en esta página solo redactará el método más común de carga, se trata del **BATCH INPUT**

# Preparando el legacy

la transacción de los legacys es **LSMW**. Una vez dentro veremos tres campos a rellenar:

* Proyecto
* Subproyecto 
* Objeto

Podremos crear siempre que sea necesario cualquiera de estos campos, pulsando SHIFT + F1 o pulsando el botón "Create new entity". 

Cabe destacar que para crear estos objetos nosotros utilizaremos una serie de programas que ya estan creados con anterioridad, para evitar realizar un paso previo de **grabación de pasos**. 

## Grabaciones de datos

Cuando no disponemos de un programa para cargar datos podemos crearlo nosotros utilizando la grabación de pasos. Si activamos esa modalidad, iremos accediendo a las diferentes transacciones y campos que queremos rellenar, SAP registrará estos pasos y al realizar la carga del batch input realizará esos mismo pasos que hemos ido haciendo durante la grabación. 

Esto concepto afina más la idea del legacy, pues se trata de cargar una serie de datos automaticamente simulando que hay una persona delante entrando en las pantallas y rellenando los campos.

## Preparación de los ficheros

Una vez tenemos el programa de carga realizado, y el proyecto, subproyecto y objeto, podremos empezar con el tratamiento del fichero para preparar la carga. Estos pasos son: 

* Maintain Object Attributes
* Maintain Source Structures
* Maintain Source Fields
* Maintain Strucutre Relations
* Maintain Field Mapping and Conversion Rules
* Maintain Fixed Values, Translations, User-Defined Routines
* Specify Files
* Assign Files
* Read Data
* Display Converted Data 
* Create Batch Input Session 
* Run Batch Input Session 

A continuación vemos todos estos pasos por los que tendremos que pasar: 

### Maintain Object Attributes 
Es en esta sección donde declararemos el modelo de nuestra carga y el programa que utilizaremos para la carga. Además de los atributos simples como nombres y descripciones 

### Maintain Source Structures
En esta sección definiremos uan tabla que contendrá los datos de la carga, posteriormente el programa se encargará de hacer el merge en la tabla madre correspondiente 

### Maintain Source Fields
En esta sección simplemente añadiremos el nombre de los campos que tendrá esta tabla interna. Deberemos indicar nombre del campo, tipo de variable (siempre será Char), su longitud máxima y una descripción. 

     Tip: para facilitar el rellenado de los datos, podemos pulsar el botón table Maintance o pulsar Control + F9 

### Maintain Strucutre Relations
Aquí se definen las relaciones, o más bien se indican las claves que tendrán que casar posteriormente con la tabla madre. 

### Maintain Field Mapping and Conversion Rules
Un paso muy importante, es el momento de indicarle al programa cual de todos los campos de la tabla madre vamos a informar y con que campo de nuestra tabla interna creada en el paso 2 y 3 se corresponden

### Maintain Fixed Values, Translations, User-Defined Routines
Este paso no suele modificarse simplemente sirve para parametrizar datos extras como valores fijos, traducciones y rutinas.

### Specify Files
En esta sección definiremos el fichero que vamos a utilizar. Los legacys utilizan ficheros de texto plano (.txt) con separación por tabulación en el directorio "Legacy Data" indicaremos la ruta completa (nombre del fichero y extensión incluidas) que servirá como fuente de datos para rellenar la tabla.  

    Tip: los nombre que aparecen en los directorios "Imported Data" y "Converted data" por defecto es una concatenación 
    del proyecto, subproyecto y nombre del objeto. En muchos cassos el nombre suele extenderse mucho y al intentar guardar 
    los datos de este paso nos salta un error indicando que hemos superado el máximo de los caracteres permitidos. Bastará 
    con hacer doble clic en estos nombres y renombrarlos. 

### Assign Files
No será necesario realizar nada, revisamos que los datos son correctos y ejecutamos 

### Read Data, Display Converted Data y Create Batch Input Session 
Para estos pasos no será necesario realizar nada, simplemente deberemos ejecutarlos y dejar que el programa haga el resto. 
Estos pasos gestionan la transformación y la inserción de los datos para generar el batch input.

### Run Batch Input Session 
Finalmente con nuestro batch input creado nos queda realizar el último paso, la carga del batch. Si hemos hecho todos los pasos correctamente y la información del fichero es correcta, al ejecutar este paso se cargarán los datos en nuestra tabla madre y una vez terminado el proceso solo quedará comprobar que las cargas se hayan completado con éxito. 

    Tip: En caso de que se necesitara información extra, el propio legacy nos sacará un pop up con la ventana que no sabe 
    informar. Para estos casos es conveniente tenerlo en cuenta y redefinirlo todo de nuevo, o cargar los datos 
    dependientes, pues si tenemos que realizar una carga de 1000 registros, son mil veces la que nos aparecerá este pop up 
    y deberemos informarlos a mano. 
