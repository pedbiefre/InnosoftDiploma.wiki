# ¿Qué es el documento de herencia del proyecto?

Desde el equipo de innosoft-diplomas 2020, queremos facilitar la posible **futura continuidad** de nuestro proyecto por parte de alumnos de la asignatura Evolución y Gestión de la Configuración del curso 2021/2022. 

Es por ello que a continuación facilitamos de manera detallada **documentación** explicativa acerca de la **jerarquía del proyecto**, pondremos en contexto dónde pondrán **localizar los elementos y funciones** que accionan cada uno de los incrementos funcionales que el equipo de innosoft-diplomas 2020 realizó durante el curso 2020/2021 y además, expondremos una serie de **posibles futuras implementaciones** que podrían llegar a ser de bastante utilidad para que los herederos del proyecto establezcan una serie de objetivos sobre los cuales poder llegar a trabajar. 

## Configuración del entorno de desarrollo.
Para una correcta configuración de la aplicación y del entorno de desarrollo que el equipo ha utilizado, puede consultar en el siguiente enlace de la Documentación del Proyecto.

https://github.com/pedbiefre/InnosoftDiploma/wiki/Documento-del-Proyecto#entorno-de-desarrollo


# Jerarquía del proyecto

En primer lugar nos gustaría analizar la actual estructura jerárquica del proyecto para así, poner en contexto y familiarizar a los futuros desarrolladores con el mismo. 

Una de las prioridades que hemos seguido durante el desarrollo de InnoSoft Diplomas, ha sido precisamente el retroceder sobre nuestros pasos y el tras realizar incrementos funcionales, comenzar con tareas de _**optimización**_ y _**reducción**_ del código fuente. Además de por supuesto, realizar una _**correcta y estructurada jerarquía**_ del mismo.

Actualmente el proyecto presenta la siguiente estructura:

* **_Diplomas_**
> ↳ DiplomasAutomaticos

> ↳ DiplomasExcepcionales

> ↳ DiplomasOrganizadores

> ↳ DiplomasPonentes

* **_innosoft_diplomas_**
> ↳ diplomas_automatico.py

> ↳ diplomas_excepcional.py

> ↳ edición.py

> ↳ emails.py

> ↳ parámetros.py

> ↳ tests.py

* **_muestras_pruebas_**
> ↳ Diferentes archivos .xlsx
* _**old**_ (carpeta con implementaciones obsoletas de diplomas extraordinarios y diplomas de ponente)
* _**resource**_
> ↳ images

> ↳ fonts
* _**.travis.yml**_
* _**InnosoftDiplomas.py**_
* **_InnosoftDiplomas.spec_**
* **_pyinstaller-4.1-py3-none-any.whl_**
* **_evidencias2020.xlsx_**
* _**requirements.txt**_
* _**README.md**_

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

### edición.py
Archivo dedicado a la gestión de la personalización de fuentes para la generación de los diplomas manuales.

* _**selecFuente(parametros)**_: Esta es la función utilizada para seleccionar fuentes (las cuales se deberán encontrar previamente en la carpeta **_/resource/fonts_**, que luego se utilizarán para la generación de los diplomas especiales.

* _**actualizarParametros(parametros, fuente)**_: Esta función provoca la actualización del parámetro fuente apuntando a la seleccionada por el usuario.

### emails.py
En este archivo se encuentran las diferentes funciones que accionan los mecanismo de envío por correo automático de los diplomas de asistencias a los asistentes con correo almacenado en el Excel procedente de Evidentia.

Este incremento funcional está compuesto por tres funciones principales.

* _**sendEmails(username, password)**_: En esta función se produce la conexión SMTP con el servidor, se cifra la conexión y tras iniciar sesión (_login()_) se producen en bucle la generación y envío de los mensaje. Tras enviar todos los correos correctamente se nos muestra un mensaje de confirmación de envío.

* _**peticionArchivo()**_: Esta función nos pide seleccionar el fichero con los datos de Evidentia para poder extraer la información.

* _**login()**_: Esta función invoca a una ventana de Tkinter donde se deberá iniciar sesión con el usuario de correo desde el cual se enviarán los correos.

> Dentro de este archivo encontramos tambien una serie de funciones auxiliares que comprueban el correcto tipo de los datos ademas de validadores sobre los elementos que se extraen de Evidentia (_nombresAuxiliar(nombres)_, _apellidosAuxiliar(apellidos)_, _usuarioAuxiliar(usuario)_, _passwordAuxiliar(password)_, _diplomaPDF(path)_, _validar_email_aux(email)_, _destinatariosAuxiliar(destinatarios)_)

### parámetros.py
En este archivo encontramos la construcción de una clase Parametros, la cual incluye los metodos **get** y **set** para los parámetros de personalización, actualmente solo se encuentra el parámetro de tipo fuente (_**get_fuente(self)**_, _**set_fuente(self,fuente**_) )

### tests.py
En este archivo, el equipo de innosoft-diplomas ha construido 36 pruebas unitarias que comprueban el funcionamiento de elementos concretos de las funciones que gestionan la generación de diplomas automáticos y manuales (**diplomas_automaticos.py** y **diploma_excepcional.py**)

Se ha construido de tal manera que existen clases por tipo de diplomas, cada clase contiene una serie de prueba que comprueban aspectos concretos de la generación un tipo de prueba especifico. Estas clases son:

* _**class DiplomaAutomaticoTestCase(TestCase)**_
* _**class DiplomasExcepcionalesTestCase(TestCase)**_
* _**class EmailsTestCase(TestCase)**_

> Para los casos de prueba es necesario generar objetos excel a partir de _**Dataframe**_ de _**pandas**_(esto se hace con el objetivo de crear ficheros de pruebas con datos erróneos y comprobar el correcto funcionamiento de nuestras herramientas de filtrado)

### muestras_pruebas
Esta carpeta se encuentra en estrecha relación con el archivo **tests.py**, pues es aquí donde se generan los archivos de extensión .xlsx a partir de los _**DataFrame**_ de _**pandas**_ requeridos por los casos de pruebas.

### resource
En esta carpeta encontramos los elementos de tipo _**recurso**_ tales como imágenes, plantillas o elementos de personalización (fuentes actualmente). Estos recursos se gestionan de manera ordenada mediante la creación de carpeta que contienen recursos similares.

* **images**: Contiene las imágenes requeridas para la construcción de la aplicación así como las plantillas de los diferentes diplomas.
* **fonts**: Contiene las posibles fuentes a seleccionar como parámetro de personalización.

### .travis.yml
Este archivo es el _**script de construcción**_ de nuestra aplicación para sincronizarlo con las herramientas de integración continua que utilizamos. En nuestro caso _**Travis-CI**_ y _**Codacy**_.

> _Mirar documentación del Proyecto para más información sobre las herramientas de integración continua._

### InnosoftDiplomas.py
Este archivo es el archivo principal de la aplicación, en el se encuentra una única función _**ventana_principal()**_ donde se realiza la construcción de toda la interfaz de usuario de la aplicación haciendo uso de _**Tkinter**_, esta interfaz está compuesta por una raíz y un menú principal desde el cual se realiza la llamada a las correspondientes funciones de generación de diplomas.

Este menú esta compuesto por las siguientes opciones (**DIPLOMAS AUTOMÁTICOS**, **DIPLOMAS EXTRAORDINARIOS**, **OPCIONES**, **ENVÍO DIPLOMAS POR CORREO** Y **SALIR**)

Ademas de establecer la imagen de fondo de la aplicación.

### InnosoftDiplomas.spec
Archivo autogenerado por PyInstaller mediante el comando `pyi-makespec --onefile InnosoftDiplomas.py`
Contiene las directrices para generar un único .exe, el cual genera Travis mediante el comando `pyinstaller InnosoftDiplomas.spec` especificado en **_travis.yml_**.

### pyinstaller-4.1-py3-none-any.whl
Archivo que requiere Travis para la correcta instalación de PyInstaller.

### evidencias2020.xlsx
Archivo Excel generado por la exportación de todos los datos desde Evidentia. Se proporciona como ejemplo de entrada de datos para la generación de diplomas automáticamente.

### requirements.txt
Archivo que contiene todas las librerías necesarias para que la aplicación pueda ser ejecutada. Para generarlo, se utilizó la herramienta [pipreqs](https://pypi.org/project/pipreqs/) y se añadieron manualmente las dependencias que se estimaron necesarias. Este archivo facilita la instalación de todas las dependencias con un solo comando: `pip install -r requirements.txt`

# Futuras implementaciones para la aplicación Innosoft Diplomas.
Desde el equipo de innosoft-diplomas 2020, hemos pensado varias propuestas para que los futuros desarrolladores del proyecto tengan unas bases sobre las cuales empezar a desarrollar nuevas funcionalidades del proyecto, en concreto, estas funcionalidades se corresponden con ampliaciones de las ya presentes.
Entre ellas proponemos:

1. Personalización de los diplomas automáticos de organizador: Al igual que está presente en los diplomas de asistencias, sería recomendable contar con opciones de personalización (BÁSICO o CUSTOM) para generar este tipo de diplomas.

2. Añadir la generación manual al formulario de personalización de los diplomas automáticos de organizador (1): Como se puede observar, los diplomas de organizador son los únicos tipos de diplomas que pueden ser generados de manera automática y manual. Por lo tanto sería útil condensar esta funcionalidad e incluirla junto con la generación de diploma BÁSICO o CUSTOM.

3. Integración con Evidentia.

4. Añadir más parámetros de personalización: Incluir entre los elementos de personalización colores para las fuentes o selección de sellos (firmas) para los diplomas.

5. Vista previa de generación de diplomas manuales: Permitiría visualizar los diplomas manuales previamente a la generación final.

