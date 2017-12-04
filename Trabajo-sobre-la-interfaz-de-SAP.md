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