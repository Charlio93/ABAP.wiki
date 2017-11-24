# Las clases de ABAP 

Aunque en la sección de programación hemos visto declaración de clases locales, el manejo con las clases a nivel global que forman parte del estándar de SAP es otra historia. 

Primero empezaremos trabajando con el concepto de la interfaz. Tanto las clases como las interfaz se generaran y modificaran desde la transaccion **se24**

# Interfaces 

Las interfaces consiste en una agrupación de métodos y atributos son increíblemente parecidas a las clases, lo único que las diferencia es que las interfaces no pueden ser instanciadas, ja que no tienen código de implementación.
Por lo tanto estos elementos nos ayudan a formar estructuras de métodos y atributos. 

Dentro de la transacción **se24** con crear un objeto con el sufijo _ZIF_ sera suficiente par poder empezar a generar nuestra interfaz.  

# Clases 

Las clases como comentábamos antes consisten en una agrupación de métodos y atributos, que estas si, podrán instanciarse en código generando un objeto, a partir del cual podremos acceder a las características definidas anteriormente. 

Para generar una clase lo haremos con el sufijo _ZCL_

En la pestaña **Interfaces** podremos añadir interfaces que hayamos generado previamente y se asignaran automáticamente los métodos y atributos.

# En código

ABAP nos permite de una manera muy fácil generar las plantillas de la clase pero ahora toca implementarlas para ello deberemos tener claros algunos conceptos.  

Existen dos declaraciones de metodos y atributos: 

*Public --> Las declaraciones publicas permiten el acceso a los atributos y metodos desde fuera
*Private --> Las declaraciones privadas solo permiten el acceso a los valores dentro de la misma clase. 

La manera habitual de trabajar consiste en poner todos los atributos en **private**, para que solo se puedan modificar dentro de la misma clase. Sin embargo si necesitamos modificar esas variables crearemos métodos **public** de obtención y modificación, los famosos métodos **set** y **get**. De manera que si queremos modificar la variable A (siento esta **privada**) bastara crear un método set_A **publico** para que desde fuera se pueda acceder al. método directamente. 

## Instancia de la clase 

Para instanciar una clase tenemos al sentencia: 

     nombre_objeto TYPE REF TO mi_clase   
     CREATE OBJECT nombre_objeto EXPOTING v_1 = vi_1....

Luego para llamar a los métodos pertinentes:

     nombre_objeto->nombre_metodo( IMPORTING... EXPORTING... )
     nombre_objeto->nombre_interfaz~nombre_metodo( IMPORTING... EXPORTING... )

Si nos fijamos en la ultima declaración para llamar un método de una clase que forma parte de una interfaz que contiene la clase, hay que hacer referencia esa interfaz antes de llamar el método tal y como se ve. 
Para declarar _types_ tedremos que hacer algo parecido, lo vemos: 

      mi_estructura TYPE mi_interfaz=>estructura_interfaz 



