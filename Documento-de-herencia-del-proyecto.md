# ¿Qué es el documento de herencia del proyecto?

Desde el equipo de innosoft-diplomas 2020, queremos facilitar la posible **futura continuidad** de nuestro proyecto por parte de alumnos de la asignatura Evolución y Gestión de la Configuración del curso 2021/2022. 

Es por ello que a continuación facilitamos de manera detallada **documentación** explicativa acerca de la **jerarquía del proyecto**, pondremos en contexto dónde pondrán **localizar los elementos y funciones** que accionan cada uno de los incrementos funcionales que el equipo de innosoft-diplomas 2020 realizó durante el curso 2020/2021 y además, expondremos una serie de **posibles futuras implementaciones** que podrían llegar a ser de bastante utilidad para que los herederos del proyecto establezcan una serie de objetivos sobre los cuales poder llegar a trabajar. 

# Jerarquía del proyecto

En primer lugar nos gustaría analizar la actual estructura jerárquica del proyecto para así, poner en contexto y familiarizar a los futuros desarrolladores con el mismo. 

Una de las prioridades que hemos seguido durante el desarrollo de InnoSoft Diplomas, ha sido precisamente el retroceder sobre nuestros pasos y el tras realizar incrementos funcionales, comenzar con tareas de _**optimización**_ y _**reducción**_ del código fuente. Además de por supuesto, realizar una _**correcta y estructurada jerarquía**_ del mismo.

Actualmente el proyecto presenta la siguiente estructura:

* _Diplomas_
> ↳ DiplomasAutomaticos

> ↳ DiplomasExcepcionales

> ↳ DiplomasOrganizadores

> ↳ DiplomasPonentes

* _innosoft_diplomas_
> ↳ diplomas_automatico.py

> ↳ diplomas_excepcional.py

> ↳ edición.py

> ↳ emails.py

> ↳ parámetros.py

> ↳ tests.py

* _muestras_pruebas_
> ↳ Diferentes archivos .xlsx
* _old_ (carpeta con implementaciones obsoletas de diplomas extraordinarios y diplomas de ponente)
* _resource_
> ↳ images

> ↳ fonts
* _.travis.yml_
* _InnosoftDiplomas.py_
* _requirements.txt_
* _README.md_

Pasamos por tanto a analizar cada una de las carpetas de esta jerarquía:

## Diplomas
El objetivo principal de la carpeta Diplomas, consiste en almacenar de manera ordenada los diplomas en formato PDF que se generan tras aplicar alguna de las funcionalidades implementadas.

En su interior encontramos 4 carpetas:
1. **DiplomasAsistencias**: Aquí se almacenarán los diplomas generados tras aplicar una Generación Automática de Diplomas de Asistencia (_**BÁSICO**_ o _**CUSTOM**_)
2. **DiplomasExcepcionales**: Aquí se almacenarán los diplomas generados tras aplicar una Generación Manual de Diplomas Especiales (_**Extraordinarios**_)
3. **DiplomasOrganizadores**: Aquí se almacenarán los generados tras aplicar una Generación Automática de Diplomas de Organizador o una Generación Manual de Diplomas Especiales (_**Organizador**_)
4. **DiplomasPonentes**: Aquí se almacenarán los diplomas generados tras aplicar una Generación Manual de Diplomas Especiales (_**Ponentes**_)

## innosoft_diplomas
El objetivo principal de esta carpeta consiste en almacenar los archivos de extensión _*.py*_ que contienen el código fuente que gestiona los diversos incrementos funcionales, para mayor comprensión pasamos a analizar cada uno de ellos y a explicar qué contienen en su interior y a qué incremento funcional dan soporte.

### diplomas_automáticos.py
En este archivo se gestionan los incrementos funcionales relacionados con la generación automática de diplomas, tanto de diplomas automáticos (BÁSICO o CUSTOM) como de diplomas de organizador.

Encontramos en su interior las siguientes funciones.
* _**formularioAutomaticoAsistencia()**_: Esta función llama al formulario en el cual podremos elegir entre realizar una generación básica o personalizada para los diplomas de asistencia.

> _def generar()_: En función del tipo de diploma elegido (básico o custom) esta función hará las llamadas correspondientes a las funciones de generación de diplomas automático enviando (si procede) los parámetros propios de la personalización.

> _def get_plantilla()_: Esta función es la encargada de seleccionar y guardar la plantilla seleccionada para realizar una generación de diplomas automáticos personalizados.

* _**pdfAutomaticoAsistenciaCustom(nombre, apellidos, eventos_asistidos, horas_totales,textos)**_: Función encargada de la generación del diploma de asistencia Custom.

* _**pdfAutomaticoAsistenciaBasico(nombre, apellidos,eventos_asistidos,horas_totales)**_: Función encargada de la generación del diploma de asistencia básico.

* _**diplomasGeneradorAsistencia(control,textos)**_: Es en esta función donde se pide seleccionar el Excel con los datos de Evidentia y se hace produce la generación de diplomas a partir de los datos seleccionados

* _**asistenciaAuxiliar(dataFrame,control,textos)**_: En esta función auxiliar se realiza un procesamiento de los datos extraídos, asegurando que son de los tipos requeridos para procesarlos, generar diplomas y descartando aquellos que no cumplen las restricciones definidas. Además de hacer llamada a las funciones que generan diplomas básicos o custom en función de nuestra selección en el formulario.

* _**pdfAutomaticoOrganizador(nombre, apellidos,comite)**_: Función encargada de la generación del diploma de organizador.

* _**diplomasGeneradorOrganizador()**_: En esta función es donde se pide seleccionar el Excel con los datos de Evidentia y se hace produce la generación de diplomas de organizador a partir de los datos seleccionados.

* _**organizadorAuxiliar(dataFrame)**_: En esta función auxiliar se realiza un procesamiento de los datos extraídos, asegurando que son de los tipos requeridos para procesarlos y generar diplomas de organizador y descartando aquellos que no cumplen las restricciones definidas.

> *_Todos los métodos de generación apuntan a las rutas especificas de almacenamiento dentro de la carpeta **Diplomas**._

### diplomas_excepcional.py
En este archivo se gestionan los mecanismos de generación de diplomas manuales (_**Extraordinarios**_, _**Ponentes**_, **_Organizador_**), la generación de estos tres tipos de diplomas se realiza únicamente con 2 funciones.

* _**def diplomasExc(tipo, parametros)**_: En esta función se realiza la generación del diploma especial en función del tipo, en su interior ademas de hacer la llamada al metodo de procesado, se define la localización de cada uno de los parámetros del diploma en la ventana de Tkinter.

* _**def processPDFExcepcional(nombre, apellidos,motivo,fecha,tipo, parametros)**_: Esta es la función de procesado de los diplomas manuales, en ella podremos encontrar los parámetros de personalización según el tipo de diploma (plantilla), la definición de la fuente a usar y los mecanismo de guardado y almacenamiento en las correspondientes carpeta.


