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

Después crearemos una clase que herede de **ZRE_CL_LOAD_REIS** esta clase es muy importante porque se encargará de hacer todo el mapeo y rellenar los datos de los sucesos en nuestra tabla de log. 

De esta tabla tendremos que redefinir estos 5 métodos: 

* _ADD_LINE_TYPE 
* _CREATE_OBJECT
* _GET_ALV_LIST_FROM_LOG
* _INSERT_LOG_ITEM
* _SET_ALV_DATA

Los iremos viendo paso a paso para saber que tenemos que hacer: 

### ADD_LINE_TYPE

### CREATE_OBJECT

### GET_ALV_LIST_FROM_LOG

### INSERT_LOG_ITEM

### SET_ALV_DATA