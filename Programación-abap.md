Para la programación de ABAP existen diferentes opciones 

* Reports (se38)     --> Son los programas lineales y planos
* Funciones (se 37)  --> Similar a los Reports pero con una funcionalidad mas acotada. Están pensados para recibir parámetros y retornar otros  
* Clases (se 24)     --> Lo que se conoce en la programación POO como Objeto 

     Tip: Siempre que necesitemos ayuda acerca de cualquier sintaxis en SAP, colocando el cursor sobre el elemento y pulsando F1 podremos acceder a su ayuda particular. 

# Reports 

Accederemos a la transacción se38 para crear uno nuevo. En el primer dialogo de creación del Report tendremos varias opciones para escojer que afectaran al comortamiento de nuestro programa, la mas importantes són: 

* Include        --> Son de carácter global, constituyen un fragmento de código que puede invocarse desde otros programas 
* Executable     --> El radicional programa con inicio y fin que ejecutara todas sus instrucciones hasta terminar su proceso

En cualquier programa, podemos disinguir una serie de fases de ejecución, trabajaremos con: 

* Inicialitzaion --> fase de declaración de varaiables 
* Start_of_Selection --> Antes de la apertura de una curren-screen 
* End_of_Selection --> Posterior al cierre de la current-screen

El uso de includes en ABAP es muy importante nos ayuda a modular el código y hacerlo mucho mas inteligible. De hecho existen algunos estándares de includes que deben tenerse en cuenta y usarse a menudo: 

* nombre_programa_top   --> Incluiremos todas aquellas variables susceptibles a ser modificadas
* nombre_programa_sel   --> Diseñaremos la pantalla de selección


# Declaración de variables

Las variables deben siempre assignarse a un TYPE. Para abap este es un paso importante, así como en java, asignas simplemente el tipo de variable, en ABAP los tipos de variables pueden contener muchisima información des de funcionalidades ayudas, textos y traducciones, por tanto es interesante siempre que declare una función comprobar que no existe antes un data element que se ajuste a nuestras necesidades, de lo contrario seria conveniente declararlo completando toda su información. 


 

