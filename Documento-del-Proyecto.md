
***
## Resumen ejecutivo
Este proyecto nace de la necesidad de la generación de diplomas para las jornadas Innosoft de la Escuela Técnica Superior de Informática, en Sevilla.

La puesta en producción de la aplicación fue priorizada al inicio del proyecto, dado que se trató de dar soporte a las jornadas Innosoft 2020. Sin embargo, ahí no acabó el trabajo, a partir de la realización de las jornadas el proyecto se renovó y se pensó en cómo expandir y generalizar la aplicación.

Se crearon Issues para distintas funcionalidades o generalizaciones con el fin de mejorar la aplicación para las jornadas Innosoft 2021 e incluso facilitar el uso de la aplicación para la generación de diplomas en otros eventos. Estas Issues se crearon pensando en que, si no fuera posible finalizarlas, servirían como idea a un equipo que herede el proyecto en un futuro como guía de cómo ampliar el proyecto.

Las principales funcionalidades de la aplicación desarrolladas son las siguientes:

* Generación de diplomas automáticos, tanto de asistencia como de organización, para las jornadas Innosoft a partir del Excel generado desde Evidentia.
* Generación de diplomas excepcionales para las jornadas Innosoft.
* Personalización de los diplomas importando imagen de fondo, personalizando el texto, seleccionando distintas fuentes... etc
* Envío de correos con los diplomas generados automáticamente a sus respectivos propietarios, para las jornadas Innosoft y según los datos que recoge el Excel de Evidentia.
* Aplicación de escritorio utilizando Tkinter para el uso intuitivo de la aplicación.

Todas estas funcionalidades han tenido un proceso para llegar a ser como son actualmente. A lo largo del desarrollo se han realizado refactorizaciones de código y generalizaciones para mejorar la usabilidad de la aplicación y reducir la complejidad cognitiva del código.

Adicionalmente, se incorporó al proyecto el uso de Travis y Codacy, de manera que el código esté siendo probado y analizado cada vez que es modificado y compartido.

A pesar de tener un comienzo accidentado, con el paso del tiempo se comenzó a utilizar la metodología GitFlow para una mejor diferenciación del estado del código en cada momento y en cada rama.

El proyecto ha requerido la colaboración del equipo con el comité de Logística de las jornadas Innosoft 2020 para comprender el funcionamiento de Evidentia y poder crear una aplicación que se ajustase al uso real que se le pudiera dar.

Para facilitar la herencia del proyecto a un futuro equipo de desarrollo, se ha preparado una guía de preparación del entorno de trabajo, así como manuales de usuario y comentarios en el código que expliquen lo más escuetamente posible, aunque sin dejar lugar a malinterpretaciones, lo que hace el mismo. Además, se han dejado abiertas algunas Issues que pueden utilizarse para ampliar el proyecto.

### Indicadores del proyecto

| Miembro del equipo | Horas | Commits | LoC | Test | Issues | Incremento |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| Alé Palacios, Francisco  | 65| 15 | 330 | 6 | 9 |Generación de diplomas automáticos de organizador|
| Biedma Fresno, Pedro  | 65| 28 | 316 | 6 | 12 |Personalización de diplomas automáticos de asistencia (básico y custom)|
| Gata Fernández, José Manuel  | 65| 18 | 532 | 6 | 8 |Generación de diplomas automáticos de asistencia|
| Losada Ostos, Guillermo  | 65| 12 | 487 | 6 | 8 |Envió automático de diplomas |
| Merino Verde, Enrique  |65| 15 | 1186 | 6 | 11 |Generación de diplomas extraordinarios|
| Yanes Ariza, Miguel  | 65| 17 | 705 | 6 | 9 |Creación de la aplicación de escritorio|

A continuación se muestran las evidencias que corroboran los datos expuestos anteriormente en la tabla. Las horas empleadas son aproximaciones, dado que no se han contabilizado.

![Contribuciones](https://media.discordapp.net/attachments/768136234287366175/800485761900085278/unknown.png?width=912&height=676)
![Issues](https://cdn.discordapp.com/attachments/527854315159945226/800313987131506709/unknown.png)
### Integración con otros equipos
No se aplica a innosoft-diplomas
***
### Descripción del sistema
InnoSoft Diplomas es una aplicación de escritorio construida en base a **Python** y **Tkinter** y haciendo uso de librerías tales como **_Numpy_**, **_Pandas_**, **_ReportLab_** y **_XlsxWriter_**.
El objetivo fundamental del sistema es el de cubrir la necesidad de la generación de certificados y diplomas en cualquier tipo de evento que requiera de la necesidad de expedir este tipo de documentos acreditativos a sus participantes de una manera sencilla, intuitiva y automática.
Como idea original, el generador de diplomas estaba orientado a cubrir su función dentro de los sucesivos eventos InnoSoft Days, celebrado en la Escuela Técnica Superior de Ingeniería Informática de Sevilla cada año, de ahí que reciba su nombre honor a la celebración de este evento. Sin embargo, la idea original ha ido evolucionando a lo largo del desarrollo hasta no solo cubrir esta necesidad concreta, sino también convirtiéndose en un generador de certificados y diplomas generalizado para poder ser utilizado en cualquier tipo de evento y pudiendo ser personalizado a gusto de cada organización.

Al ejecutar la aplicación InnosoftDiplomas, se nos abrirá una aplicación de escritorio que contará con un menú superior donde se organizan de forma separada los distintos tipos de diplomas que pueden ser expedidos en función al tipo de generación aplicada, además encontrará las opciones de personalización de fuentes así como la opción del envío automático de los diplomas por correo.
Este menú y ventana principales (así como todas las ventanas de la aplicación) han sido construidos en base a Tkinter, estándar para la generación de interfaces gráficas de usuario en Python.

Durante la realización del proyecto, se han realizado las siguientes funcionalidades destacables a comentar.

* Generación **automática** de diplomas de **asistencia** (básico y custom)
* Generación **automática** de diplomas de **organizador**.
* Generación de **diplomas especiales** (extraordinarios, ponente y organizador externo)
* Generación de **diplomas genéricos**
* **Personalización** de textos, plantillas y fuentes.
* **Envío automático** de diplomas por **correos**.

Todas y cada una de estas funcionalidades han sido desarrolladas desde cero por la totalidad de los miembros que componen el equipo de desarrollo.
Si realizamos un análisis funcional y arquitectónico por cada una de las funcionalidades, encontramos:
En primer lugar la generación de los diplomas automáticos, quizás la funcionalidad más interesante del proyecto, ya que permite realizar la generación de una considerable cantidad de diplomas en poco tiempo, ayudando a reducir notablemente los costes de tiempo que se podrían acometer a causa de la generación manual de cada diploma.

Para estas funcionalidades concretas ( Generación de diplomas automáticos de asistentes y generación de diplomas automáticos de organizador), hacemos uso de los **datos** que la aplicación **Evidentia** (usada por los diversos comités organizadores para la gestión de InnoSoft Days) nos permite exportar en formato Excel.

Esta información contiene campos tales como nombre de los asistentes a las jornadas, apellidos, tipo de asistencia, comité (usado en la generación de diplomas de organizador), eventos asistidos u horas totales entre otros. El poder tratar con estos datos mediante el uso de las librerías Numpy y Pandas, hace que podamos extraer los campos que realmente nos son útiles para la generación de este tipo de diplomas.

Si en la aplicación nos centramos en diplomas automáticos de asistencia y hacemos click en la opción, encontrará la primera configuración posible, obtener diplomas automáticos **BÁSICO** o **CUSTOM**. La diferencia entre ambos es que si hacemos uso de la opción BÁSICO, únicamente tendremos la opción de elegir donde se encuentra nuestro fichero excel a procesar, la plantilla será la elegida por defecto para las jornadas y no se ofrecerá ningún tipo de personalización extra, mientras que si escogemos la opción CUSTOM, se podrá acceder a un abanico de personalización de los diferentes textos que aparezcan en el diploma así como la plantilla a seleccionar, lo que ofrece un grado de personalización acorde a los gustos de los comités organizativos que harán uso de la aplicación.

La opción de poder permitir a los propios usuarios el poder generar sus diplomas con la mayor personalización posible era uno de los objetivos fundamentales de este proyecto, ya que abre puertas a una mayor cantidad de usuario que hagan uso de la aplicación.
Internamente la gestión de la generación de diplomas automáticos (tanto de asistencia básico o custom como de organizador), se genera de tal manera que cuentan con funciones principales que tienen como objetivo seleccionar el fichero de extensión excel, leerlo y hacer llamadas a las funciones auxiliares correspondientes las cuales se encargan de procesar los datos leídos y aplicar diversas operaciones internas tales como guardar en variables los elementos deseados, definir la fuente a aplicar en la escritura, definir la plantilla sobre la que se va a trabajar y colocar en base a un sistema de coordenadas lo datos guardados en las variables para que aparezcan correctamente representados sobre el diploma una vez que se guarden y generen.

La generación de los diplomas se hace mediante el uso de una librería llamada **_reportlab_** la cual nos permite implementar herramientas y bases para la generación de archivos con extensión pdf en Python.

El equipo de desarrollo utilizó estas herramientas, para favorecernos en sí de la posibilidad de generar archivos PDF y obtener así un mecanismo cómodo y un formato estándar e internacionalizado para nuestros archivos generados.

Si continuamos analizando las funcionalidades dentro de la aplicación principal, a continuación encontramos la generación de los diplomas especiales.
Este tipo de diplomas tienen por objetivo el ofrecer a un selecto grupo de personas una certificación especial por su labor realizada dentro del evento. El equipo hace la distinción entre 3 tipos, encontrando diplomas extraordinario, diplomas de ponentes y diplomas de organizador (se aplica este tipo de diploma para cubrir las posibles no presencia de organizadores externos dentro de Evidentia).

La implementación de este tipo de diplomas pasa en primer lugar por la inserción en las correspondientes labels de las ventana de **_Tkinter_** , de la información a mostrar en los diplomas, esa información es recogida por la función de procesado de diplomas excepcionales y tras la aplicación de la plantilla correspondiente (existe una para cada tipo de diploma especial) y la fuente de texto a usar, se aplica sobre la plantilla seleccionada en el correspondiente espacio marcado por las coordenadas.

De la misma manera que se generan los diplomas extraordinarios, de ponentes y de organizadores externos, también se ha implementado la posibilidad de generar un número concreto de diplomas genéricos. Enfocado, sobre todo, a jornadas presenciales en las que no se pudiese llevar cuenta de la asistencia debido a asistentes ajenos a la ETSII, en este caso.

Para facilitar la tarea de localización de los diplomas generados, todas las opciones cuentan con una pequeña ventana informativa, la cual se lanza si todo ha funcionado correctamente, que indica el número de diplomas generados (aplicable únicamente a diplomas automáticos) y la ruta donde el usuario podrá encontrar el resultado de aplicar los mecanismos de generación.

Siguiendo con la descripción del sistema, a continuación se encuentra las opciones de personalización.

En concreto encontramos el selector de fuentes, el cual mediante una ventana y un OptionList nos permite seleccionar entre las fuentes instaladas en el sistema (se pueden añadir más fuentes así como mas plantillas introduciendolas en las respectivas carpetas fonts e images de la carpeta resources). Como se ha explicado anteriormente, las opciones de personalización de sistema se encuentran fundamentalmente vinculadas a la generación de diplomas de asistencia automáticos, aunque no se descarta la implementación futura de elección de colores para las fuentes o tamaño de las mismas.
Por último encontramos la funcionalidad de enviar diplomas por correo automaticamente, la cual puede ser de gran utilidad para el comité encargado de gestionar las asistencias ya que puede reducir sustancialmente la carga de trabajo que provoca el realizar los envíos manualmente.

Al hacer click en la opción de envío automático, se abrirá una nueva pestaña para iniciar sesión y una vez hecho login con nuestra cuenta de correos desde donde enviaremos los diplomas, se puede realizar el envío de los diplomas a los usuarios benefactores del mismo.

Por último, en el menú de la ventana principal de la aplicación encontraremos la opción de poder salir de la aplicación y cerrar la misma.

Además de las implementación que son tangibles por los usuarios, es necesario indicar que el sistema se ha construido llevando a cabo _**buenas prácticas**_ tales como ordenación de archivos según una **jerarquía** lógica de **carpetas**, **comentarios** de código para facilitar la tarea de futuros desarrolladores o generalizar las rutas de exportación de los diplomas de tal manera que queden siempre dentro del propio directorio del proyecto y sea más fácil de gestionar.

Cabe destacar la realización de **pruebas unitarias** sobre los elementos testeables del código que se han realizado con el objetivo de aumentar la cobertura y corroborar el correcto funcionamiento de las restricciones de las diversas funciones a la hora de proceder a analizar los datos externos previos a la generación.


***


### Visión global del proceso de desarrollo
El proceso de desarrollo ha evolucionado conforme avanzaba el proyecto. Esto es debido a que en un principio se pensó en dar soporte a las jornadas Innosoft 2020, con la dificultad de que el periodo tiempo para el desarrollo desde que dió comienzo el proyecto hasta que se realizaron las jornadas era reducido.

Debido a esto, el proyecto comenzó deprisa y no se definieron muy bien los procesos, por lo que, al principio, el repositorio en Git solo disponía de **una rama main** en la que se encontraba todo el código fuente de la aplicación. En contra de las buenas prácticas, en esta rama había código que a veces no funcionaba correctamente, pero era la forma más rápida de desarrollar la aplicación desde cero para el equipo.

Partiendo de la base de que sólo se tenía una rama main, el proceso de desarrollo **era** simple:

> 1. Creación de Issue en GitHub con el nombre de la funcionalidad a desarrollar.
> 2. Asignación de la issue a la persona o personas que fueran encargadas de su desarrollo.
> 3. Hacer pull del repositorio, recogiendo los cambios más recientes para mantenerlos actualizados.
> 4. Apertura del proyecto en el IDE que tengamos configurado y desarrollo de la funcionalidad
> 5. Una vez desarrollada, realización de pruebas para comprobar si la funcionalidad está bien integrada en la aplicación.
> 6. Comprobación de que el resto de funcionalidades ya implementadas que eran funcionales lo siguen siendo.
> 7. En caso de que las pruebas de **5** y **6** no hayan tenido un resultado satisfactorio, búsqueda y corrección de errores.
> 8. Commit y push del trabajo realizado, explicando en el mensaje de commit lo que se ha desarrollado y detallando los cambios que podrían afectar a otras funcionalidades en un futuro.

Para evitar el máximo número de errores de integración posible el equipo decidió trabajar de esta forma al tener una sola rama. El trabajo era secuencial y se realizaba en muchas ocasiones por conjuntos de personas comprobando el código a medida que se escribía de manera telemática vía Discord. Gracias a esto el trabajo logró realizarse sin errores de manera eficiente.

Una vez concluidas las jornadas Innosoft 2020, el equipo se reunió con el tutor para acordar posibles funcionalidades para la aplicación. A partir de este momento, el repositorio se reestructuró de manera que el proceso fuera más paralelizable y estuviera más detallado.

El proceso se modificó para que en la rama **main** siempre hubiera código que permitiera ejecutar la aplicación sin errores. Se creó una rama **develop** a partir de main y se estableció que para poder trabajar en paralelo sin necesidad de resolver demasiados conflictos en los merge, era buena idea generar **una rama para cada issue** de funcionalidad nueva. 

De esta manera sería posible tener en la rama **main** el código funcional por completo, en la rama **develop** el código nuevo que requiere pruebas de haberse integrado correctamente y en las **ramas por issue** habría código nuevo.

Si se quiere implementar una nueva funcionalidad, el proceso a seguir **actualmente** es el siguiente:

> 1. Creación de la issue en GitHub con un nombre lo más explicativo posible. En caso de ser necesario, añadir una explicación de en qué consiste la funcionalidad en la descripción.
> 2. Asignación de la issue a la persona o grupo de personas que vayan a estar implicadas en su desarrollo. 
 > 3. Movimiento de la issue de *To Do* a *In Progress*.
 > 4. Creación de una rama con un nombre referente a la issue a partir de develop.
> 5. Desarrollo de la funcionalidad en la nueva rama, haciendo commit y push con cada avance significativo para facilitar a otra persona la incorporación al desarrollo de la funcionalidad si fuera necesario.
> 6. Comprobación de que todo lo desarrollado funciona y no ha producido errores colaterales en otras funcionalidades.
> 7. En caso de que en el paso **6** se descubran errores, corrección de éstos explicando lo realizado y el error encontrado brevemente en un mensaje de commit.
 > 8. Hacer merge de la rama de la issue a develop
> 9. Comprobar si en develop se han producido más errores debido al merge, lanzando pruebas de regresión y realizando una comprobación manual de la aplicación para asegurarse de que no han habido problemas con la interfaz de usuario. 
> 10. Una vez integrado todo correctamente en develop, si la issue contiene suficiente como para considerarse un incremento funcional, hacer merge a main
> 11. Comprobación de que se integra el código correctamente en la rama main, realizando pruebas de regresión y pruebas manuales para la interfaz de la aplicación.
> 12. Mover la issue de *In Progress* a *Done* y cerrarla

Como puede verse, este proceso es más elaborado que el primero que se tenía. El principal fundamento seguido para la definición de este proceso es la detección temprana de fallos. Se pretende localizar todo error en el código lo antes posible para que no acarree futuros problemas y sea más difícil de localizar.

El tratamiento de errores se hace al momento: siempre que se detecta un error en el código se trata de solventar. Actualmente no se ha encontrado un error tan complicado que requiera la creación de una issue propia, pero en caso de encontrarlo, se trataría de esa manera. 

Una de las directrices que trata de seguirse es que todo el código en cualquier rama, no solo en la rama main, donde es obligatorio, sea ejecutable por sí solo y no elimine temporalmente ninguna funcionalidad (exceptuando, obviamente, las ramas de funcionalidades nuevas, en las que no se tendrá código nuevo de las ramas paralelas)

Mediante este proceso es fácil incorporarse al desarrollo de una issue, dado que simplemente hay que hacer checkout a la rama de la misma, que contendrá el esqueleto principal de la aplicación definido en develop. 

Cabe destacar que aunque se ha posibilitado el trabajo en paralelo con este método, el equipo sigue trabajando en grupo vía telemática, comprobando el código en tiempo real según se programa. Esto, para este proyecto está resultando clave, dado que la aplicación está desarrollada con librerías que el equipo desconocía hasta que se inició el proyecto. Mientras alguien programa, otro puede estar comprobando su código mientras busca información en la documentación de las librerías en busca de posibles métodos que no se estén teniendo en cuenta y que faciliten el desarrollo.

***
### Entorno de desarrollo
Para la implementación de la aplicación InnoSoft Diplomas, se han utilizado los siguientes entornos de desarrollo por parte de los miembros del equipo de desarrollo.

| Sistema Operativo | Python (version) |IDE|
| ------------- | ------------- |------------- |
| Windows 10| 3.8.5 / 3.8.6|Visual Studio Code|
| Windows 10| 3.8.5 |PyCharm|
| Linux - Manjaro| 3.8.5 |PyCharm|


**Instalación de Python**

El unico requisito necesario para poder ejecutar sin ningún tipo de problemas la aplicación de InnoSoft Diplomas es tener una instalación del lenguaje Python en su versión 3.8.X, para ello, diríjase al siguiente enlace:

`https://www.python.org/downloads/`

A continuación proceda a realizar la instalación de la versión **3.8**, el equipo de desarrollo recomienda el uso de la versión **3.8.5** o en su defecto, la versión **3.8.6**, la cuales han sido utilizadas durante el proceso de desarrollo de la aplicación y por tanto otorgan una compatibilidad testada a la hora de la ejecución.

Una vez instalado Python, si desea consultar o ejecutar el código fuente, se recomienda la instalación de un IDE que permita leer y ejecutar archivos con extensión (.py), propias del lenguaje de programación Python. El equipo de desarrollo recomienda Visual Studio Code por ser el IDE utilizado durante las labores de desarrollo.

**Instalación del IDE Visual Studio Code (opcional)**

Para realizar la instalación de Visual Studio Code, visite el siguiente enlace, descargue el instalador y ejecutelo.

`https://code.visualstudio.com/download`

Una vez realizado los pasos previos, tiene su equipo preparado para ejecutar sin mayores problemas la aplicación InnoSoft Diplomas.

**Los pasos para instalar el sistema son los siguientes:**

En primer lugar es necesario clonar el repositorio.

`git clone https://github.com/pedbiefre/InnosoftDiploma.git`

A continuación se ofrecen dos alternativas para la ejecucion de la aplicación.

**1. Ejecución del archivo .py del código fuente**

En nuestro **IDE** o bien desde un **terminal**, nos dirigimos y abrimos la carpeta _InnosoftDiplomas_ generada a partir del clonar el repositorio en el paso anterior y una vez abierto:

**1.1 Instalamos los requisitos del sistema**

`pip install requirements.txt`

**1.2 Ejecutamos el archivo .py**

* Si se está usando un IDE,  seleccionamos el archivo InnosoftDiplomas.py (el cual se encuentra en la raíz del proyecto) y ejecutamos el archivo.
* Si se está desde un terminal, llamamos al comando:
 `python InnosoftDiplomas.py` y ejecutamos.

Tras realizar esto se podrá observar cómo se abre la ventana principal generada con _**Tkinter**_ de la aplicación correctamente y se podrá comenzar a hacer uso del sistema.

**2. Ejecución del archivo .exe que contiene la aplicación.**

Para realizar este tipo de ejecución, es necesario **descargar previamente el .exe** desde el **siguiente enlace** de MEGA (proximamente) el cual se deberá meter en la clonada previamente y NO deberá moverse de esta ruta.

Una vez descargado el archivo .exe y tras colocarlo en el directorio especificado, situase en el directorio de la aplicación y ejecute el archivo, si la instalación se ha llevado a cabo correctamente, se iniciará la aplicación InnoSoft Diplomas y podrá hacer uso de las funcionalidades ofrecidas.

**CONSIDERACIONES**

Gracias a realizar un desarrollo en diferentes sistemas operativos, podemos afirmar, que la aplicación se ha desarrollado correctamente para poder ser ejecutada desde cualquier tipo de sistema Windows o cualquier distribución de Linux sin presentar ningún tipo de problemas.

Aquellos usuarios de distribuciones de Linux que deseen ejecutar la aplicación desde el .exe podrán hacerlo haciendo uso de Wine, la herramienta ofertada por Linux que permite ejecutar aplicaciones de Windows.



***
### Gestión de incidencias

Dentro del equipo de innosoft-diplomas, hemos realizado un proceso organizado y ordenado para la gestión de las incidencias del proyecto a desarrollar.

En concreto, el proceso de gestión de estas incidencias se basa en el correcto uso de la sección Project de GitHub, pero sobre todo en el correcto uso de la extensión ZenHub, para la gestión de proyectos desde GitHub.

Al tratarse de un tipo de equipo donde solo ocurren incidencias internas, ya que no existe integración con otros grupos que delegan en la generación de incidencias externas, se procede a explicar con sumo detalle el proceso correcto que el equipo de desarrollo ha utilizado para gestionar todas y cada una de las incidencias internas que han surgido a lo largo del desarrollo completo del producto.
Con se indica, las incidencias internas son aquellas relacionadas con el propio equipo de desarrollo.

Para empezar, señalamos que el equipo de desarrollo genera incidencias en función de los objetivos a alcanzar para lograr una óptima solución para el producto, así pues, en primer lugar el equipo cuenta con un simple tablero Kanban, para la gestión y consulta rápida pero no detallada de la gestión y estado de las incidencias del proyecto. Este tablero, cuenta con tres columnas:

* **To Do**, En la cual se encuentran aquellas incidencias que no se han comenzado a resolver.

* **In Progress**, donde encontraremos aquellas incidencias que han empezado a ser gestionadas por el equipo de desarrollo pero que no se han finalizado.

* **Done**, columna final donde se recogen aquellas incidencias que se han terminado de solventar.

A pesar de ser este método uno de los mas utilizados y comunes para la gestión simple y eficaz de las incidencias, el equipo de trabajo decidió realizar una gestión más concreta de las mismas, utilizando, como se indico anteriormente, Zenhub. 

Gracias al uso de Zenhub, podemos obtener no solo un seguimiento detallado de las incidencias, sino también, informes de gran valor que nos indican como se ha ido adaptando el equipo a las fechas topes de entrega y como se ha adaptado al uso de metodologías ágiles durante el desarrollo.

* _**¿Cómo y cuándo se generan incidencias dentro de innosoft-diplomas?**_

En primer lugar, el equipo de desarrollo se reúne en una reunión y se produce un intercambio de ideas entre todos con el objetivo de seleccionar aquellas que proporcionen mayor valor a la solución y que aporten a nuestro proyecto, funcionalidades únicas distintivas del resto de proyecto competidores.

Una vez seleccionada las incidencias, las cuales obligatoriamente deben abarcar el ciclo completo de desarrollo del software además de la correspondiente documentación, se procede a analizar dichas incidencias.

Comúnmente ocurre, que las incidencias que el equipo de desarrollo ha pensado son demasiado grande e inabarcables para una asignación unipersonal. Por tanto se requiere que estas sean divididas en incidencias más pequeñas y más fácilmente abordable. 

Nuestras incidencias están construidas de una manera peculiar, cada una de ellas contiene cierta información útil que permite conocer a fondo en qué consiste, localizarla dentro del ciclo de vida del software, conocer cual será su tiempo limite de desarrollo y qué persona/s están asignadas para resolverla.

Estas características se denominan: **_Labels_**, **_Milestone_**, **_Assignes_**.

En concreto, dentro de nuestro proyecto, las Labels o etiquetas, pueden tener varios tipos, siendo estos:

* **Documentation**, las incidencias marcadas con esta etiqueta son aquellas destinadas a labores de documentación sobre el proyecto, medidas, diarios, etc.

* **Enhancement**, son incidencias que trabajan para obtener una nueva funcionalidad dentro del proyecto.

* **Testing**, son incidencias dedicadas a realización de labores de pruebas sobre el código generado, para comprobar el correcto funcionamiento de este.

Dentro de _Milestone_, encontraremos información sobre a que milestone o sprint pertenece la incidencia. Conocido el milestone podemos saber cual es el tiempo límite de realización de la tarea. Dentro de nuestro proyecto, todas las tareas quedan englobadas en dos milestones en concreto:

* **Jornadas InnoSoft 2020**, tareas realizadas para dar soporte al comité que gestiona las asistencias a las jornadas 2020. Estas tareas hacen que el entregable sea un producto minino viable y que da el soporte mínimo para automatizar labore propias de dicho comité.

* **Jornadas InnoSoft 2021**, tareas que se realizan para dar futuro soporte al comité que se encargará de gestionar las asistencias en las futuras jornadas de 2021. Estas tareas completan el producto mínimo entregado en las jornadas de 2020 además de incluir nuevas funcionalidades que lo convierte en un competente generador de diplomas.

Por último, dentro de **Assignes**, se gestionará la asignación del personal dentro del equipo de desarrollo encargado de la correcta realización de estas incidencias. Además de la correcta gestión de estas dentro del propio tablero Kanban y de Zenhub.

Las incidencias una vez separadas y divididas correctamente, son creadas por la totalidad del equipo de desarrollo, entre los cuales se discute y se acuerda quienes serán los encargados de realizar las incidencias.

Todas las incidencias excepto aquellas que contienen la etiqueta Documentation, señalan a uno o varios commit dentro de la gestión de código en ramas que se explica en el siguiente apartado.

Una vez explicado cómo y cuándo se generan las incidencias y cuál es el contenido de las mismas, pasamos a explicar cual ha sido la plantilla de gestión de incidencias que equipo ha seguido.

Como se ha mencionado repetidas veces dentro de este apartado, se ha hecho uso de la herramienta Zenhub para la gestión de incidencias, su tablero ofrece un abanico de columnas las cuales son utilizadas por el equipo de desarrollo para conocer exactamente el estado de una incidencia.
En concreto las columnas que ofrece Zenhub para su gestión de incidencias son New Issues, Icebox, Product Backlog, Sprint Backlog, In Progress, Review/QA, Done, Closed.

* **New Issues**, en esta columna se sitúan todas aquellas incidencias de reciente creación y que no se han gestionado aún. Se encuentran a la espera de asignación de personal, milestone y label.

* **Icebox**, en esta columna se sitúan aquellas incidencias que no se sabe a ciencia cierta si van a ser resueltas o no, no tienen asignación de milestone, pero se toman en cuenta para posibles futuras implementaciones. 

* **Product Backlog**, en esta columna se sitúan, todas las incidencias a realizar para solventar el proyecto, independientemente de su milestone asignado.

* **Sprint Backlog**, en esta columna se encuentran las incidencias que se realizaran durante el milestone en curso y que generan nuevas funcionalidades y valor a la aplicación.

* **In Progress**, en esta columna se encuentran las incidencias que se han empezado a gestionar y resolver pero que no están finalizadas.

* **Review/QA**, en esta columna se encuentran las incidencias que se han terminado de resolver pero que requieren de una revisión o aseguramiento de la calidad por parte de otro miembro del equipo antes de considerarlas finalizadas.

* **Done**, en esta columna se encuentran las incidencias que se han terminado de solventar por completo.

* **Closed**, en esta columna se encuentran las incidencias finalizadas que se han dado por cerradas.

Si ponemos todo en práctica y generamos una incidencia de ejemplo, como _Envío de Correos Automáticos_, el proceso a seguir para cumplimentar la gestión de esta incidencia de una manera correcta sería la siguiente.

> 1. El equipo de desarrollo se reúne y acuerda la funcionalidad “Envío de Diplomas por Correos Automáticos”.
> 2. Se genera una nueva incidencias y se le atribuyen las propiedades requeridas, en este caso tendrá como label (Enhancement), como milestone (Jornadas Innosoft 2021) y como assignes (Guillermo Losada Ostos).
> 3. Esta nueva incidencia aparece en nuestro tablero en la columna New Issues, pero como va a ser realizada dentro del Sprint actual, se mueva hacia Sprint Backlog.
> 4. Una vez ahí se produce la gestión del código fuente donde se genera una rama para solventar esta funcionalidad.
> 5. Cuando el miembro comienza a realizar la incidencia, mueve la misma desde Sprint Backlog hasta In Progress.
> 6. Cuando decide que dicha funcionalidad está terminada la mueve hasta Review/QA donde otro compañero realizará un testeo de la misma en busca de incongruencias u errores y asegurará la calidad de la misma.
> 7. Una vez solventado los errores (si existen), se da la tarea por finalizada y se mueve a Done.
> 8. Si esta no requiere de ningún tipo de tratamiento más se mueve a Closed y se da por cerrada y resuelta dicha incidencia.
> 9. La incidencia cerrada aparece tachada junto a las demás incidencias del proyecto que se han dado por terminadas y cerradas en la columna Closed.

Como se aprecia, este método de gestión de incidencias es sumamente organizado y requiere de pasos previos y una continua atención para que en sí la totalidad de la gestión de incidencias cobre sentido y todos los miembros del equipo, para el caso del ejemplo anterior, conozcan con total exactitud el estado de la incidencia “Envío de Diplomas por Correo Automáticos”. 

Se observa que la gestión de las incidencias está estrechamente relacionada con la gestión del código fuente, en el siguiente apartado se especifica de una manera concisa en qué consiste y cómo el equipo la ha abordado.


***
### Gestión del código fuente
El proceso de gestión de código fuente se ha enfocado de una manera variable, siendo posible hacer commit de una cantidad de cambios pequeña o hacerlo de un gran número de cambios en el código.
El código se considera preparado para hacerse commit cuando cumple las siguientes condiciones:
1. Se ha realizado un cambio de importancia en el código
2. Se ha comprobado que el cambio funciona por sí mismo
Para realizar el commit, hay que estar desarrollando en la misma rama a la que el código modificado pertenece, es decir, si estamos realizando cambios a la funcionalidad de generación de diplomas automáticos, el cambio deberá subirse a la rama de esa misma feature.
La excepción con esto es cuando se detectan errores que no son lo suficientemente grandes como para crear una rama de hotfix. En estos casos, se implementa el cambio en la rama en la que se esté programando la feature que sea, en la que se haya encontrado el error y se desarrolla el cambio para solucionarlo. Una vez completado, se realiza un commit con estos cambios.

Como ejemplo de commits realizados siguiendo estas pautas, podemos encontrar los siguientes:
1. [Implementación envío automático de diplomas por correo](https://github.com/pedbiefre/InnosoftDiploma/commit/103ffb0158745a9d3b99c5c4d767db22897e90e7)
2. [Actualización funcionalidad envío correos](https://github.com/pedbiefre/InnosoftDiploma/commit/3a3395c3f5ff1ef2f94296b95403f48a72c04b9e)
3. [Errores en tests corregidos](https://github.com/pedbiefre/InnosoftDiploma/commit/019acc9fe1497568f04c3a6a9a921b7db55ef100)

Al ser un proyecto Innosoft, el equipo no ha trabajado integrándose con uno que lo englobe, por lo que el repositorio se ha gestionado enteramente para este proyecto por los integrantes de este proyecto. El repositorio está estructurado siguiendo un esquema de GitFlow, con las siguientes ramas:

* main: Rama principal del proyecto, en la que se encuentra todo el código funcional que se ha verificado para realizar una release.
* develop: Rama principal de desarrollo, en la que se encuentra código de desarrollo, es decir, puede haber momentos en los que esta rama tenga algún error de integración fruto de un mal merge de las ramas feature. En esta rama a veces se implementan "parches" rápidos a errores encontrados en el código por los que no merece la pena abrir una nueva rama.
* feature: Ramas que parten de develop y que se generan para cada feature nueva a implementar. En ellas se desarrolla el código que generará la característica requerida. Una vez finalizado el desarrollo, estas ramas vuelven a hacer merge a develop, requiriendo en algunas ocasiones de solución de conflictos de mergeo derivados de la modificación de archivos coincidentes en varias ramas feature.
* release: Ramas que sirven para la preparación y liberación de una nueva versión del producto. En ellas se concentra el incremento funcional generado en la rama develop, que normalmente llegados a este punto ya ha sido integrado y probado. Para la preparación de la release se realizan pruebas de interfaz de usuario manualmente, se comprueba que todas las funcionalidades ya desarrolladas y las que van a ser incorporadas en la nueva versión funcionen correctamente entre sí. Es en estas ramas en las que se solucionan todos los errores no detectados durante el desarrollo y donde se incorpora documentación al proyecto, tales como READMEs, o pequeños archivos de explicación de configuraciones de la aplicación.
* hotfix: Ramas de corrección de errores. Son ramas que parten de develop o de master, según dónde se localicen los errores. Se crean una vez se detecta un error o un conjunto de errores tan grandes que son inabarcables en un solo commit. Una vez se resuelven los fallos, se vuelven a mergear a develop, si partieron de esta, o a master y a develop, si partieron de master. Estas ramas no pueden existir si se está preparando una release, dado que es ahí donde se deben solucionar todos los errores que se encuentren.

El modo de uso de esta estructura desde que se comienza a trabajar hasta que se lanza la versión del producto, sin que se encontrasen errores que supusieran la creación de una rama hotfix, es el siguiente:
1. Implementación de incrementos funcionales en ramas feature, generadas de 1 en 1 para cada funcionalidad a desarrollar.
2. Merge e integración de las ramas feature en develop, tratando los errores que se encuentren fruto de posibles conflictos.
3. Creación de rama release a partir de develop para la preparación de la versión a lanzar, realizando pruebas en ella con todo el código de develop y solucionando cualquier error encontrado durante las pruebas, de manera que la versión tenga todos los errores encontrados resueltos. Creación o actualización de los documentos de la aplicación, tales como el README o archivos de configuración.
4. Merge de la rama release a main, etiquetando la versión de la aplicación y comprobando que en el merge no ha habido conflictos y, de haberlos, solucionarlos para que todo funcione correctamente.

En cualquier momento de este proceso, salvo a partir del paso 3, podría detectarse un error de gran magnitud en main o develop que requiriera de la creación de una rama hotfix para ser resuelto. En esta rama no solo se busca solucionar el error por el cual ha sido creada, sino que se estudian las posibles soluciones del mismo y se trazan posibles consecuencias que haya de aplicar cada solución, pudiendo generar estas errores de propagación, que deberán solucionarse también, de manera que la funcionalidad o funcionalidades a las que afectaba el error original terminen siendo completamente utilizables tal y como se estableció. Además, deberá comprobarse que la solución no cree nuevos conflictos con otras funcionalidades que tengan relación, directa o indirecta, con la funcionalidad del error original.

***
### Gestión de la construcción e integración continua

Una parte fundamental del desarrollo de la aplicación InnoSoft Diplomas es la continua gestión que se hace de la integración continua cada vez que uno de los miembros del equipo añade un incremento funcional al conjunto total o bien a su respectiva rama.

Desde el punto de vista técnico es fundamental **_garantizar la consistencia_** de estos cambios y son necesarios mecanismos que nos proporcionen cierta _**información sobre la integridad del proyecto**_ cada vez que estos cambios son añadidos. 

Es por ello por lo que desde innosoft-diplomas hacemos uso de herramientas tales como **Travis-CI** o **Codacy** para llevar un control de la integridad del equipo y analizar una serie de métricas interesantes que nos aportan información útil y de valor para tener en cuenta en futuras correcciones, modificaciones o nuevas implementaciones de código.

De esta manera, logramos que a partir de un commit de código fuente, es posible realizar de forma automática procesos tales como:
* Comprobación de la compilación del código fuente.
* Generación en cualquier entorno de trabajo (requiere la especifica configuración en las herramientas de integración continua)
* Ejecución de pruebas automáticas (Aspecto muy interesante para el equipo de desarrollo).
* Despliegue automático (Generación automática de ejecutable de despliegue local)

**¿Qué proceso de integración continua usa innosoft-diplomas?**

Nuestro equipo de desarrollo tiene configurada las herramientas de tal manera que al realizar un commit de código fuente dentro de nuestro repositorio de GitHub, independientemente cuando se realice, las herramientas **Travis-CI** y **Codacy** comienzan a realizar una serie de operaciones internas que miden la correcta compilación, generación de entorno, cobertura del código fuente, complejidad, etc. 

Además de una amplia gama de métricas adicionales orientadas en cierto modo a proyecto de otra índole al nuestro pero que miden aspectos de la calidad con un nivel de detalle sorprendente y que genera una gran cantidad de información útil para analizar.

**¿Qué herramientas de integración continua dan soporte al proyecto innosoft-diplomas?**

Como se ha mencionado anteriormente, dentro del entorno de innosoft-diplomas, tenemos configuradas dos herramientas que guían nuestro soporte de la integración continua, estas dos herramientas son **Travis-CI** y **Codacy**.

En primer lugar, pasamos a analizar la primera de ellas:

_**Travis-CI**_, es un servicio de integración continúa alojado dentro de nuestro repositorio de GitHub, el cual tiene como objetivo crear y probar nuestro proyecto cada vez que se le ha ordenado, en nuestro caso, cada vez que se realiza un commit de código fuente.

Travis-Ci nos ofrece un amplio abanico de ventajas, pero si tenemos que destacar algunos, serían la automatización de tareas que antes realizábamos manualmente, por ejemplo, ejecución de tests (más adelante hablaremos de como se realizaban estas pruebas antes de utilizar Travis-CI) y sobre todo la ventaja de poder probar nuestra aplicación, junto con las librerías que requiere en múltiples configuraciones diferentes a la nuestra y sin necesidad de tener el sistema instalado localmente.

Cuando se produce un push de código fuente hacia nuestro repositorio, Travis acciona sus mecanismos y comienza a realizar una serie de operaciones las cuales en su totalidad denomina Build, dentro de estas operaciones encontramos:

> 1. Clonación de los últimos cambios del repositorio hacia su máquina virtual.
> 2. Instalación del pip de Python (pip install -U pip) para la posterior instalación de los requisitos.
> 3. Instalación de los requisitos del sistema (pip install -r requirements.txt)
> 4. Instalación de las herramientas de medición de la cobertura del código (pip install coverage) y (pip install codacy-coverage).
> 5. Ejecución de las pruebas unitarias del código fuente (python tests.py), siendo tests.py nuestro archivo donde se encuentran las actuales pruebas unitarias y que previamente teníamos que ejecutar manualmente, proceso que actualmente gracias a Travis-Ci se realiza automáticamente e incluso en menor tiempo.
> 6. Ejecución de la cobertura del código, medida que aparece mejor mostrada en el panel de Codacy y que posteriormente comentaremos.

Una vez terminado este conjunto de operaciones, Travis-Ci nos devuelve el resultado de estas (resultado de la Build), este puede ser de dos tipos:

* **_Failed_**, seguido de un error especifico, indica que una o mas de una de las operaciones previas no se ha realizado correctamente y que, por lo tanto, la integridad del proyecto puede verse afectada por los últimos cambios que se han realizado.

* _**Passed**_, este estado se indica mediante una línea de código en el terminal de Travis tal que: Done. Your build exited with 0. Con ello nuestra herramienta de integración continua nos indica que todas las operaciones se han realizado correctamente y que la integridad de nuestro proyecto no se ha visto mermada por los nuevos cambios que se han introducido.

Travis-Ci nos proporciona además vistas sobre las configuraciones de la build que se han utilizado para la ejecución de las operaciones y el entorno virtual en el que se han desarrollado las mismas.

Podemos incluso ver, un historial con todas las requests que se han realizado a Travis-Ci y el estado de la build tras la ejecución de las operaciones. Nos aparece información tal como la rama donde se produjo, el tiempo desde que se realizó, el mensaje del commit, un identificador y el estado final de la build.

En segundo lugar, tenemos _**Codacy**_, una herramienta que nos ayuda a analizar aspectos tales como la deuda técnica, la calidad, complejidad o cobertura de pruebas. Como se ha podido ver, ambas herramientas que el equipo de desarrollo utiliza se encuentran sincronizadas, de tal manera que dentro de la propia build de Travis-CI ya se comienzan a iniciar los procesos y operaciones de medición propios de Codacy.

Cuando accedemos al panel de Codacy tras realizar un commit de código fuente encontramos numerosas métricas entre las que se encuentran:

* En primer lugar, encontramos una gráfica similar a la que Zenhub genera y denomina Burndown, ya que indica las incidencias que se van completando dentro de cada milestone de desarrollo.

* Podemos observar encima de esta grafica medidas generales tales como las incidencias extraídas del análisis del código (las cuales pueden ser de tipo estilo de código, seguridad, errores graves, rendimiento, compatibilidad o código no utilizado), complejidad del código, duplicación de código y cobertura de código.

> * **Estilo de código**, son errores debido a malas identaciones del código, errores en las importaciones o meras incongruencias sin mayores importancias.
> * **Seguridad**, son errores que afectan a la seguridad global del proyecto, normalmente están mas orientados a proyectos que hagan uso de la web o se desplieguen sobre la misma.
> * **Errores graves**, son errores que afectan de manera negativa al proyecto y deben ser resueltos.
> * **Rendimiento**, son errores que afectan al rendimiento de la aplicación, normalmente pueden surgir debido a la elevada complejidad de ciertas funciones.
> * **Compatibilidad**, marca errores de compatibilidad con el entorno de desarrollo utilizado.
> * **Código no utilizado**, son errores que indican que existen lineas de códigos de las cuales no se está verdaderamente haciendo uso y que por lo tanto no son útiles dentro del ámbito del proyecto.

* Bajo al grafica obtenemos un informe mas detallado sobre las incidencias detectadas, donde se expone cuantas se han localizado y el tipo de cada una de ellas (cabe mencionar que la integridad del proyecto no se ve afectada en las incidencias de tipo estilo de código) y se expone un informe detallado de la cobertura del código realizado hasta el momento.

* En cobertura de código encontramos tres categorías para la misma, las cuales son:

> * **Without coverage**, indica aquellos archivos que no cuentan con cobertura por parte de las pruebas unitarias.
> * **Not up to standars**, indica aquellos archivos que cuentan con cobertura por parte de las pruebas unitarias pero que no están adaptados a los cánones y estándares indicados por Codacy para la elaboración de pruebas unitarias.
> * **Up to standars**, indica aquellos archivos cuentan con cobertura por parte de pruebas unitarias y además están realizados en base a los cánones y estándares indicados por Codacy para la elaboración de prueba unitarias.

Además, obtenemos diversa información que puede ser útil para realizar un seguimiento del proyecto. En la ventana commits, al igual que en Travis-Ci obtenemos un listado de los últimos commits que se han analizado con información sobre los mismos.

Una vista interesante aparece en Files, donde el proyecto se descompone por los archivos que lo conforman y se nos muestra información sobre las incidencias, duplicaciones, complejidad y cobertura de código de cada uno de ellos. Esta información es útil para localizar de una manera rápida errores que afecten a la integridad del proyecto o analizar que partes de nuestro proyecto cuenta con una complejidad mayor a reducir.
En la vista de issues, aparecen la totalidad de las incidencias de código organizadas por la categoria que Codacy les atribuye y pueden ser localizadas exactamente.

Para terminar, es importante comentar que la integración con Travis-Ci se realiza desde el apartado de Settings, donde mediante el uso de un token podemos conectar ambas plataformas y lograr integrarlas perfectamente de tal manera que cuando se realice un commit, se activen automáticamente los mecanismo de ambas herramientas y comiencen a realizar sus operaciones y mediciones.

***
### Gestión de liberaciones, despliegue y entregas

Las liberaciones, o releases, de la aplicación InnosoftDiplomas se generan cuando el equipo pone en común los cambios que se han realizado desde la última y se decide si se han producido suficientes cambios en el código como para realizar una. Estas reuniones para la puesta en común de cambios realizados se realizan periódicamente y en ellas se expone el avance del proyecto en cada issue establecida. 

Para la gestión de liberaciones, el proceso de gestión de las ramas del repositorio es de la siguiente manera:
1. Una vez se han desarrollado las funcionalidades y están en develop, se crea una rama release con la versión que vaya a generarse de la aplicación.
2. Se comprueba que todas las funcionalidades están bien integradas y que no haya errores, lanzando pruebas de regresión y probando a mano la aplicación.
3.  Se implementan soluciones a todos los errores encontrados y se añade o actualiza la documentación que lo requiera, por ejemplo, el README.
4. Se crea la Tag de Git con la versión en cuestión de la liberación y se realiza el push de la rama para iniciar el mecanismo automático de la generación de la release. Travis utiliza la librería pyinstaller para generar un .exe que se sube a la release.
5. Comprobación manual de que el exe se ha generado correctamente y paso de la release del estado "borrador" a publicada, en caso de que todo vaya bien.
6. Merge de la rama release a main y a develop.

La licencia que se ha aplicado a InnosoftDiplomas es _**GNU General Public License v3.0**_. Esta licencia permite:
* Uso comercial de la aplicación. Se permite que este material y sus derivados puedan ser usados con propósitos comerciales.
* Distribución. Se permite que el material bajo esta licencia sea distribuido.
* Modificación. Se permite que el material bajo esta licencia pueda ser modificado.
* Uso privado. La aplicación podrá ser modificada y utilizada en privado.

Esta licencia tiene las siguientes condiciones de uso:
* El código fuente debe estar disponible cuando se distribuya el material bajo esta licencia.
* Aviso de licencia y copyright. Un aviso de la licencia y del copyright deberá ser incluido junto con el material distribuido.
* Misma licencia. Las modificaciones del material bajo esta licencia deberán ser liberados junto con esta misma licencia. En algunos casos, podría usarse una licencia similar o relacionada con esta.
* Los cambios realizados al material bajo esta licencia deberán estar documentados.

Esta licencia tiene las siguientes limitaciones:
* Esta licencia tiene una limitación de responsabilidad.
* Garantía. Esta licencia establece explícitamente que no provee de ninguna garantía.

Se ha escogido esta licencia por ser copyleft, lo que permite la personalización del código y la distribución del mismo y de modificaciones de otros usuarios, obligando a que todo el material modificado distribuido sea documentado y posea la misma licencia, para que esto permitiera, si llegase el caso, que se formase una comunidad de desarrolladores entorno a la generación de diplomas para eventos.

InnosoftDiplomas es, desde su inicio, una **aplicación de escritorio**. Es por esto que la realización del despliegue no se ha hecho en la nube en plataformas como Heroku o Docker, sino que se ha pensado en un despliegue en local, generalizado para llegar al máximo posible de usuarios, sin importar su sistema. En un principio, se intentó realizar el empaquetamiento de la aplicación mediante [Snapcraft](https://snapcraft.io/) pero, dado el limitado conocimiento del equipo acerca de esta tecnología y la dificultad que suponía la recopilación de información acerca de esto, finalmente se decidió generar la aplicación automáticamente en formato **_"exe"_**.

Para llegar a conseguir esto, se recabó información acerca de la posibilidad de generar un archivo ejecutable automáticamente con el push a GitHub. Esta búsqueda se centró en la utilización de Travis para ello, dado que es una tecnología que ya estaba implementada en el proyecto. Se encontró una guía para la generación de archivos ejecutables integrada con Travis y GitHub, de manera que éste se subiera en una release que, según se quisiera, podría ser publicada directamente o ser un borrador que debiera verificar un desarrollador primero. Para esto se requería hacer uso de la librería PyInstaller, que requiere de un archivo _**"InnosoftDiplomas.spec"**_ que especifique las características del ejecutable a crear, además de la modificación del archivo _**travis.yml**_ para la correcta generación y subida del archivo en una release. El siguiente enlace es el que se utilizó para llevar a cabo la [generación automática del exe con una release utilizando Travis](https://ruszkow.ski/posts/2019-10-21-travis-+-pyinstaller-+-github-releases/).

Por último, respecto al **ejecutable**, cabe destacar que es **necesaria la descarga del código correspondiente a la release** para la que fue generado y colocarlo en el directorio raíz del mismo. El ejecutable necesita algunos resources que no se han logrado empaquetar por completo en el .exe y que sin ellos, tan sólo se abrirá una consola de Windows en negro, que se cerraría tras unos segundos.

Para la gestión de entregas del proyecto, el equipo se ha enfocado mayoritariamente en la generación de **releases funcionales**. Es decir, llegado un Milestone, el equipo comprobaba los issues que se habían previsto hacer para el **Milestone** y su implementación en el proyecto.
Se comprobaba, principalmente, el estado del proyecto en su rama develop, para la realización de una **release**. Para ello, se accionaban los mecanismos anteriormente mencionados para la preparación y liberación de una nueva versión de la aplicación. Adicionalmente, si el Milestone lo precisaba, el equipo desarrollaba y preparaba tanto la documentación como los vídeos requeridos para la entrega, una vez la versión nueva de la aplicación estaba liberada.

El equipo ha acordado la utilización de un etiquetado semántico de la siguiente forma:
> X.Y.Z, donde diferenciamos:
> * X: Versión mayor del producto, incrementa con el agregado de nuevas funcionalidades probadas.
> * Y: Versión menor del producto, incrementa cuando se incluyen algunos arreglos mayores a la aplicación o variaciones de las funcionalidades ya creadas.
> * Z: Versión de corrección de errores, incrementa cuando se aplican soluciones a errores que en conjunto son suficientes como para crear una nueva release. Suele ser incrementada tras la finalización de una rama hotfix.

Este etiquetado sigue una jerarquía en la cual, si una de las versiones superiores incrementa, el resto vuelve a ser 0. Como se ha explicado anteriormente, la jerarquía utilizada va en orden de izquierda a derecha, siendo X la versión más importante del producto y Z la que menos cambios introduciría. Siguiendo este esquema, una vez X se incrementase, tanto Y como Z pasarían a ser 0 de nuevo. Sin embargo, si Y incrementase, X mantendría su versión, mientras que Z pasaría a ser 0. Sucedería distinto con Z, que al ser incrementada, no provoca el reinicio de ningún otro contador de versiones.

***
### Ejercicio de propuesta de cambio

Es esta sección se pasa a analizar como el equipo de innosoft-diplomas, aborda la gestión de un cambio dentro de todo el proceso de la evolución y gestión de la configuración. Este manual se realizará proponiendo una nueva funcionalidad genérica, la cual puede ser sustituida por cualquier tipo de cambio.

A lo largo del desarrollo de esta guía llamaremos a esta funcionalidad “NuevaFuncionalidad”.
En primer lugar, cuando el equipo de desarrollo recibe la incidencia, se reúne y la analiza para comprobar su dimensión y gestionarla. Si esta incidencia es de alta dimensión, se divide en otras mas pequeñas. Si es abordable por uno de los subequipos de trabajo, se sigue el siguiente proceso:

1. Creación de la incidencia dentro de Zenhub, dentro de la incidencia se especifica un nombre (_“NuevaFuncionalidad”_) y una descripción detallada del objetivo de la incidencia. A su vez se le otorga una **_Label_** (descriptiva del tipo de funcionalidad que sea), una **_Asignación_** a los miembros del equipo encargado de solventar dicha incidencia (_Por ejemplo Miembro1 y Miembro2_), el **_Milestone_** en el que se desarrollará dicha funcionalidad.

2. El conjunto de miembros del equipo incorpora la incidencia al Milestone actual, moviendo la misma desde **New** a **Sprint Backlog** (_tablero de Zenhub_)

3. En tercer lugar, uno de los miembros asignados a la incidencia, _por ejemplo Miembro1_ mueve la incidencia en los paneles de _Projects_ y _Zenhub_ desde **To Do o Sprint Backlog** hacia **In Progress**

4. Como hemos definido anteriormente, el equipo de desarrollo hace uso de la técnica **_pair-programming_** por lo que uno de los miembros asignados (_Miembro 2_) realizará la siguiente gestión del código fuente.

* Clonación del repositorio `git clone https://github.com/pedbiefre/InnosoftDiploma.git`
* Creación de una rama para la nueva funcionalidad `git branch nombreRamaFuncionalidad develop`
* Cambio hacia la rama creada `git switch nombreRamaFuncionalidad`
* Implementación de la solución.

5. Tras implementar los cambios, se realiza una subida de los mismos hacia el repositorio.
* Añade todos los ficheros cambiados `git add .`
* Realiza el commit de los mismos indicando un mensaje descriptivo `git commit -am “mensaje descriptivo”`
* Los sube al repositorio `git push`

6. El miembro del equipo que está realizando pair-programming mueve la incidencia desde **In Progress** hasta **Review/QA** donde realizará una revisión del trabajo del compañero.
* Clonación del repositorio `git clone https://github.com/pedbiefre/InnosoftDiploma.git`
* Cambio a la rama de trabajo `git switch nombreRamaFuncionalidad`
* Comprobación del correcto funcionamiento.

7. Tras comprobar el correcto funcionamiento, se realiza una petición **_merge pull request_**, si existen incongruencias serán resueltas y cuando la compatibilidad de GitHub marque un estado de aceptación se realizará el merge con la rama de develop.

8. El realizar este proceso acciona las herramientas de integración continua (**Travis-CI** y **Codacy**) y se iniciarán los procesos marcados en el script de construcción. Una vez terminado, Travis-CI nos devolverá la correcta ejecución del script (que incluye las pruebas del código fuente) y Codacy nos devolverá un informe con las métricas de calidad correspondientes.

9. Si los cambios se han implementado correctamente, el “Miembro1” mueve la incidencia desde **Review/QA** hasta **Done** (Permanecerá aquí hasta que se considere terminada por completo, momento en el que se pasará a **Closed**). Si no se han realizado una solución apropiada el Miembro1 vuelve a ejecutar el paso (5).

10. Una vez integrado todo correctamente en develop, si la issue contiene suficiente como para considerarse un incremento funcional, se crea una rama release con `git branch release-(número de versión nuevo) develop`. Para más información acerca del versionado, compruebe cómo se realiza en [Gestión de liberaciones, despliegue y entregas](https://github.com/pedbiefre/InnosoftDiploma/wiki/Documento-del-Proyecto#gesti%C3%B3n-de-liberaciones-despliegue-y-entregas)

11. Preparación de la release realizando pruebas, corrigiendo errores que puedan encontrarse y añadiendo o actualizando la documentación que lo necesite, como el README.

12. Creación de la Tag con la versión de la aplicación utilizando `git tag (número de versión nuevo) ` y realización del `git push`. Esto hará que se accione el mecanismo de generación automática del archivo ejecutable en una release que por defecto, tendrá el estado de _"Draft"_ o, borrador.

13. Descarga del código de la release y el ejecutable, colocación del archivo ejecutable en la raíz del proyecto y ejecución del mismo, comprobando que se haya generado correctamente y mantenga las funcionalidades que deberían estar presentes en la release. 

14. Si el ejecutable se ha generado correctamente, cambio de la release de Draft a Publicada.

15. Hacer merge a main y a develop mediante una **_merge pull request_** gestionada como en el paso (7).

16. Este proceso acciona de nuevo las herramientas de integración continua tal como se indica en el paso (8)

17. Por último, se comprueba el correcto funcionamiento de la aplicación al completo con la funcionalidad “NuevaFuncionalidad” presente en main.

### Conclusiones y trabajo futuro

El equipo innosoft-diplomas 2020 extrae como **aspectos positivos** los siguientes puntos.
* Gracias al desarrollo de un proyecto de tipo “**innosoft**” hemos podido ampliar nuestro abanico de conocimientos y tecnologías un poco más, ya que hemos podido conocer una nueva rama de desarrollo que hasta ahora no habíamos explorado durante el transcurso del grado como es el **desarrollo de aplicaciones de escritorio**.

* Todo ello haciendo uso de una tecnología puntera como es **Python** y experimentando las infinitas vías y posibilidades de desarrollo que ofrece el uso de sus **_librerías_**.

* En lo que refiere al desarrollo de una aplicación de escritorio, hemos de concluir que **Tkinter**, la herramienta usada por el equipo de desarrollo para elaborar esta tarea ofrece una solución muy competitiva para el desarrollo de este tipo de software haciendo uso de Python.

* El coordinarnos con el **_comité de logística_** y el proponer un producto mínimo viable para las _**Jornadas InnoSoft 2020**_, ha sido un reto muy similar a trabajar con un cliente real, ya que hemos intentado cumplir satisfactoriamente y dentro del plazo con los requisitos de este proyecto.

* En cuanto a la _**gestión de las incidencias**_ , el equipo coincide que la extensión de **Zenhub** ha facilitado notablemente esta tarea, esto sumado al conocimiento previo de la herramienta ha logrado que se haya gestionado correcta y eficientemente las incidencias del proyecto.

* La _**gestión del código fuente**_ ha sido una prioridad a la hora de desarrollar las funcionalidades. El mantenimiento de las ramas principales y las _releases_ con el correcto versionado y actualización han sido fundamentales en las fases finales del proyecto.

* El conocer la construcción e implementación de herramientas de _**integración continua**_ tales como **Travis-CI** o **Codacy** en nuestro proyecto nos ha proporcionado una nueva visión de la calidad dentro de los proyectos informáticos. Concluimos que estos conocimientos serán de gran utilidad y validez en nuestros futuros proyectos personales y profesionales.

* Analizando la coordinación como grupo, concluimos que la aplicación de **pair-programming** (_o Programación en Pareja requiere que dos programadores participen en un esfuerzo combinado de desarrollo._) ha aumentado notablemente la productividad de los miembros del equipo y a pesar de que cada miembro tiene asignado su incremento funcional, todos y cada uno han aportado en el resto de las funcionalidades siempre que ha sido necesaria ayuda.

En cuanto a _**trabajo futuro**_ , creemos que la aplicación InnoSoft Diplomas puede expandirse aún más, por ello a pesar de que actualmente se pueda dar soporte a los aspectos básicos de asistencia de las **_Jornadas InnoSoft 2021_**, animamos a los futuros alumnos a continuar con el desarrollo de la aplicación para que así conozcan de primera mano las ventajas que se han expuesto anteriormente.

Por ello, hemos querido dedicar un apartado dentro de esta Wiki a explicar detalladamente nuestro proyecto y así activar un sencillo mecanismo de **herencia** de este con los futuros desarrolladores.

Haciendo click en este enlace podrá acceder a la página de **Documento de Herencia de Proyecto.**

https://github.com/pedbiefre/InnosoftDiploma/wiki/Documento-de-herencia-del-proyecto 


