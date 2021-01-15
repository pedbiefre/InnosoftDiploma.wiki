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
