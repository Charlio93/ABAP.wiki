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

## Generar vistas de actualización

Una vez ya se han creado las tablas custom que contendrán los valores discretos de nuestros dominios, deberemos crear una vista de actualización para esas tablas para permitir que todos los usuarios puedan acceder a esas tablas y meter los valores discretos que ellos quieran. A tener en cuenta: 

* Estas vistas las crearemos desde la transacción _**se11**_ 
* Podemos nombrarlas como queramos pero es recomendable, que lo hagamos simplemente añadiéndole una **V** al final del prefijo, el prefijo quedaría como _**ZREV**_
* A la hora de crear la vista recordar crearla como **actualización** 
* En el apartado **"Cond.conexión"** añadir el nombre de la tabla a la que le queremos añadir la vista, luego deberemos asegurarnos de que se enlaza con la otra tabla y aparecen ambas. 
* En la pestaña **"cpo.vista"** tenemos que asegurarnos de que están todos los campo que queremos de ambas tablas! ojo no hara falta hacer una vista extra para la tabla de la descripción, bastará con añadir el campo a esta vista. 
* Guardar en un bloc de notas las vistas generadas, por si un caso las tuvieran que rellenar los funcionales. 


## Añadir los datos discretos 

Ahora simplemente tendremos que acceder desde la transacción **se16n** y poner las vistas que hemos generado, las ejecutaremos y añadiremos las entradas correspondientes. 
 
 
## Creación de los dominios

En la transacción _**se11**_ crearemos nuevos dominios. Deberemos tener en cuenta: 

* Utilizar nuestro estándar añadiendo el sufijo _**ZZD**_ a los dominios. 
* Momento de especificar el tipo y longitud de los campos tal y como se especifique en el _DF_
* Añadir la tabla de valores discretos si lo requiere