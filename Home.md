# Guia de desarrollo procedimientos Batch

#### Arquitectura. Versión Preliminar

## Índice

- [General](#general)
- [Objetivos](#objetivos)
- [Invocación por línea de comando](#invocación-por-línea-de-comando)
  - [Pasaje de parámetros de ejecución por línea de comando](#pasaje-de-parámetros-de-ejecución-por-línea-de-comando)
  - [Tipo de notación de los parámetros](#tipo-de-notación-de-los-parámetros)
    - [Notación posicional](#notación-posicional)
    - [Notación Nominal](#notación-nominal)
  - [Claridad en los nombres de los parámetros](#claridad-en-los-nombres-de-los-parámetros)
- [Parámetros de configuración](#parámetros-de-configuración)
  - [Parámetros esperados en un archivo de configuración](#parámetros-esperados-en-un-archivo-de-configuración)
  - [Parámetros NO esperados para un archivo de configuración](#parámetros-no-esperados-para-un-archivo-de-configuración)
- [Archivos de entrada y salida](#archivos-de-entrada-y-salida)
  - [Evitar solo aceptar archivos de entrada con nombre fijo o estructura de nombre fija](#evitar-solo-aceptar-archivos-de-entrada-con-nombre-fijo-o-estructura-de-nombre-fija)
  - [Consideración especial 1: Proceso que se alimenta de N archivos de entrada](#consideración-especial-1-proceso-que-se-alimenta-de-n-archivos-de-entrada)
  - [Consideración especial 2: Proceso que se alimenta con archivos de nombre determinado](#consideración-especial-2-proceso-que-se-alimenta-con-archivos-de-nombre-determinado)
  - [Evitar generar archivos de salida con nombre fijo](#evitar-generar-archivos-de-salida-con-nombre-fijo)

---

## General

En base a las experiencias obtenidas en el desarrollo de programas batch en la organización, se pretende generar una breve guía a fin de estandarizar su desarrollo.

Los lineamientos estarán acompañados de justificaciones, ejemplos y contraejemplos y serán transparentes a la tecnología utilizada. Los mismos estarán separados en dos secciones: **Consideraciones de Diseño** y **Consideraciones de Desarrollo**.

## Objetivos

- Registrar prácticas convenientes para el desarrollo de programas batch buscando la seguridad al procesar los datos ante eventuales fallas de infraestructura o programación.
- Ayudar a mejorar los tiempos de implementación describiendo situaciones y problemas comunes al desarrollo de batch y las técnicas para solucionarlos.
- Ayudar a mejorar los tiempos de despliegue, describiendo las posibilidades del software de automatización de los mismos (Control-M).
- Generar una guía de técnicas y estrategias para asistir al desarrollador de programas batch.
- Lograr la mayor similitud posible entre los batch generados a partir de esta guía, tanto en la invocación como en la funcionalidad, a fin de tratar de estandarizar su comportamiento.

## Sección 1: Consideraciones de diseño

### Invocación por línea de comando

A continuación se listan los criterios a tener en cuenta al crear el aplicativo para recibir parámetros de ejecución por línea de comando.

#### Pasaje de parámetros de ejecución por línea de comando

Todos los datos necesarios para la ejecución del proceso que no correspondan a configuración del ambiente, deberán ser **pasados por la línea de comandos**. No deberá usarse el archivo de configuración para esto, ya que esto dificulta de sobremanera la automatización del mismo, obligando a quien lo automatiza a abrir dicho archivo y escribir en la posición correspondiente al parámetro, el valor que se quiere pasar al proceso a ejecutar. 
Los archivos de configuración se deberán reservar exclusivamente para guardar parámetros de configuración estáticos que normalmente **no cambian entre ejecuciones, (por ej. cadenas de conexión, URLs de servicios, rutas de logs) ** y no definen la ejecución.


##### Ejemplo:
En un batch que procesa un archivo de entrada y devuelve uno procesado a la salida, tanto el nombre del archivo de entrada como el del archivo de salida deberían ser pasados por línea de comando.
```sh
\>Compresor c:\temp\entrada.txt c:\temp\salida.zip
```

### Tipo de notación de los parámetros

Existen dos tipos de notaciones posibles para el pasaje de parámetros, el uso de una u otra, se preferirá en base a la cantidad de parámetros del proceso.

#### Notación posicional

Es la recomendada para procesos que requieran pocos parámetros.

##### Ejemplo:
```sh
\>copy c:\temp\hola.txt c:\temp\copiaHola.txt
```
Donde el primer parámetro es el archivo de origen y el segundo es el de salida.

#### Notación Nominal

Si el proceso requiere muchos parámetros de entrada (más de 3 o múltiples rutas de archivos), se recomienda utilizar notación nominal, es decir, con una etiqueta o modificador adelante que detalle el nombre del parámetro.

##### Ejemplo:
```sh
\>ResumenSaldos -inputfilepath=c:\temp\origenSaldos.txt -outputfilepath=c:\temp\resumenSalida.txt -processedfolder=c:\temp\procesados -errorfilepath=c:\temp\errores -test
```
La línea de invocación se hace más larga, pero gana claridad y se evitan potenciales errores, además de que permite alterar el orden de invocación de los parámetros.

### Claridad en los nombres de los parámetros

Si se utiliza notación nominal, se recomienda:

- Si el parámetro corresponde a una ruta de archivo completa, usar el sufijo `path`.
- Si el parámetro representa solo el nombre de un archivo, usar el sufijo `filename`.
- Si el parámetro representa una carpeta o directorio, usar los sufijos `folder`, `directory` o `directorio`.
- Si el parámetro es un modificador de operación, usar una palabra descriptiva de su funcionalidad.

##### Ejemplos:

**NO RECOMENDADO:**
```sh
\>FileMerger -entrada=c:\temp -p1=c:\temp\salida.txt -modo=1
```

**RECOMENDADO:**
```sh
\>FileMerger -inputfolder=c:\temp -outputfilepath=c:\temp\salida.txt -modo=entrelazado
```

## Parámetros de configuración

Anteriormente se habló de cuando no usar los archivos de configuración, en esta sección se analiza la naturaleza de los parámetros indicados para figurar en dicho archivo.

### Parámetros esperados en un archivo de configuración

Serán aquellos que definen el comportamiento de la aplicación y **no cambian con cada ejecución**:

##### Ejemplos:
- Cadenas de conexión de bases de datos.
- URLs de servicios.
- Número de reintentos de conexión.
- Directorios de logs.
- Templates de logs, mails, etc.

### Parámetros **NO** esperados para un archivo de configuración

Como contraparte, los no apropiados serán los que no cumplan con el criterio antes mencionado.

##### Ejemplos:
- Nombre del archivo de entrada a procesar.
- Fechas con las cuales ejecutar el proceso.
- Cualquier parámetro propio de la ejecución que se está realizando y pueda cambiar en la próxima ejecución.

## Archivos de entrada y salida

Dado que es muy común encontrarse con el desarrollo de un proceso que tome archivos de entrada y/o genere de salida, en esta sección se detallarán algunas sugerencias de diseño para agilizar la gestión del mismo.

### Evitar solo aceptar archivos de entrada con nombre fijo o estructura de nombre fija

Dicha recomendación está especialmente dirigida a aquellos archivos de entrada que provengan desde Mainframe u otro proceso automatizado. La misma se debe a que dicho proceso previo puede tener su propio criterio para nombrar los archivos, el cual puede diferir con el nombre que nosotros esperamos, lo que obligaría al implementador a agregar otro proceso intermedio para renombrar el archivo antes de pasarlo al nuestro.
Incluso no teniendo un proceso previo que genere el archivo con un cierto formato de nombre, estaríamos obligando a que se programe una lógica especial para renombrar el archivo solo para alimentar a nuestro proceso.   
Además se pretende que la información viaje dentro del archivo y no en el nombre del mismo, el cual puede ser fácilmente alterado por error.  
Este problema se evita muy fácilmente agregando un parámetro como _**-inputfilepath**_ para que _**Control-M detalle la ruta completa del archivo de entrada por línea de comandos**_, de esta manera cuando se realice el despliegue no se deberá programar ninguna lógica de creación de nombres y dicho nombre puede ser guardado en una variable de Control-M para reutilizarla de forma directa con nuestro proceso, el cual confiará en el archivo que se le pasó como parámetro, y sólo analizará si es apropiado **revisando su contenido, no su nombre**.

#### Consideración especial 1: Proceso que se alimenta de N archivos de entrada

Nuestro proceso se alimenta de N archivos, donde N no puede ser conocido a priori, o bien puede ser engorroso que Control-M lo averigue. En este caso, sería muy trabajoso configurar  Control-M para que cree una línea de comandos donde se detallen todos los N aleatorios archivos de entrada. La solución más apropiada es crear un parámetro de entrada llamado _**-inputfolder**_ el cual definirá la carpeta en donde se colocaran todos los archivos a procesar sin tener cuidado de cuantos sean. En este caso, a diferencia de lo mencionado anteriormente, si puede ser apropiado filtrar los archivos a procesar por un nombre en particular, por ejemplo “DB00?-*.txt”

#### Consideración especial 2: Proceso que se alimenta con archivos de nombre determinado

En caso de que sea necesario o inevitable contar con un nombre determinado para el archivo de entrada, se recomienda definir la estructura del mismo con una expresión regular en el archivo de configuración, para que se pueda realizar la validación del mismo y sea fácil de cambiar en caso de una necesidad.

### Evitar generar archivos de salida con nombre fijo
Surge por razones similares a lo expuesto en la sección anterior. **Se sugiere por flexibilidad y comodidad, que se permita que Control-M defina el nombre y la carpeta de salida** pasando el path (directorio más nombre de archivo) por línea de comando en algún parámetro del estilo _**-outputfilepath**_

#### Consideración especial 1: Proceso que genera “N” archivos de salida.
En este caso se aconseja tener un parámetro de entrada tipo _**-outputfolder**_ en donde solo se detalle la carpeta donde el proceso dejará todos los archivos de salida. Esto evita tener que definir N parámetros en la línea de comandos para definir dichos paths.

#### Consideración especial 2: Evitar en lo posible generar archivos de salida con un nombre compuesto por HHMMSS.  
En caso de tener que generar un archivo con nombre determinado, **evitar colocar en su nombre la hora, minuto y segundo** (como máximo usar año, mes y día), ya que si esto sucede, y dicho archivo de salida debe ser copiado a otra parte, o transmitido a Mainframe, Control-M no podrá saber el nombre del archivo, ya que no puede saber el segundo exacto de su creación como para armar su nombre y buscarlo. Esta práctica si podría ser aceptada en nombres de archivos de log, pero no de negocio.

### Evitar de ser posible, tomar información de los nombres de los archivos
Así como se aconsejó evitar aceptar archivos con nombre fijo determinado, se aconseja de ser posible no validar archivos por su nombre, y hacerlo por su contenido. Los archivos con fechas en su nombre, muchas veces llevan la fecha de su creación, pero esta no coincide con la fecha de negocio a procesar. Se debe prestar especial atención a esto. Es preferible que el batch acepte cualquier formato de nombre y no valide un formato predeterminado. La validación del mismo se deberá hacer dentro del contenido.

### Evitar esperar archivos de entrada en una carpeta fija o configurada en el archivo de configuración
Entendiendo por carpeta fija a:
* Nombre de carpeta hardcodeada en el código
* Configurada en archivo de configuración
* Carpeta donde se encuentra el ejecutable del batch
Hacer esto quita posibilidades a la integración del programa con el flujo de trabajo, ya que en algunas ocasiones se necesita crear toda una estructura de carpetas por cada ejecución (por ejemplo una estructura de carpetas por cada fecha de ejecución). En esta situación la carpeta de entrada cambiará con cada ejecución.
El caso de una carpeta fija “hardcodeada” en el código es aún peor, dado que la misma podría no existir o no estar disponible para su uso.
Al igual que el issue anterior, se solucionan recibiendo como parámetro el path completo del archivo por línea de comando.

## Validacion de registros y Cancelación/No cancelación de ejecución
En cada caso en particular se deberá evaluar la criticidad de la información procesada y la urgencia de la misma y dependiendo de ella, decidir que hacer ante por ejemplo, el hecho de encontrar una linea erroena en un archivo.

#### Ejemplo de caso donde se sugiere cancelar
En caso de no tratarse de un proceso crítico, o bien un proceso en donde se deba validar algún totalizador en un header o footer del archivo, se sugiere validar previamente el la totalidad de los registros (incluyendo los totalizadores en caso de tenerlos) **antes de realizar cualquier acción como modificar una base o  consumir un servicio**, y en caso de encontrar algun problema, cancelar la ejecuión, informando en los logs y la salida el/los errores encontrados informando de ser posible los números de líneas.
Se sugiere enfáticamente **no intentar salvar o reinterpretar la informacion de una línea que no cumple con el formato especificado para que tenga sentido. Si hay una linea que no cumple el formato, entonces el archivo no es válido, por lo tanto se rechaza al comienzo del proceso antes de llegar a modificar cualquier dato en una base o consumir un servicio externo.**

#### Ejemplo de caso donde se sugiere continuar  
Caso de un batch que registra pagos que deban ser incorporados con urgencia tomados de un archivo de texto generado por otro proceso. Se sugiere que los registros se procesen y si llegara a aparecer una linea errónea, la misma se saltee y se continue con la siguiente. La idea es que no se frene todo el proceso solo por una línea errónea. En este caso tener en cuenta lo siguiente:
1. En este caso se debe loguear en el archivo de log, el número de línea errónea y en lo posible la misma línea completa.
2. Se deberá generar un archivo de lineas fallidas donde se coloquen todas las lineas falladas. La idea de esto, es que el proceso que generó el archivo de entrada con errores, tenga un mecanismo para reprocesarlas, o bien, se pueda entregar al area responsable para que los analice (en lo posible de forma automatizada)
3. El proceso deberá terminar con un código que refleje que el procesamiento funcionó, pero hubo al menos una línea fallida en el archivo de entrada.


## Modos de Diagnóstico/Modificadores y ayuda
A fin de agilizar la salida a producción evitando fallas invalidantes en la configuración y/o despliegue del batch que se descubrirán durante los ciclos de prueba o producción (con los graves contratiempos que ellos implica), se recomienda dotar al proceso de un modo especial de diagnóstico para que pueda ser ejecutado pluego de la instalación.  
El mismo deberá, en lo posible testear las conexiones y recursos necesarios para operar. Pensado para que sea una herramienta para TyP y lo ejecute para poder chequear si la instalación es correcta.  
Una buena manera de recapitular todos los servicios utilizados, es releyendo el archivo de configuración, para tener una idea de que se puede diagnosticar.
### Ejemplo de puntos a diagnosticar
* Conexiones a bases de datos: Puede ser ejecutando la instrucción “Select 1” en SQL Server o bien “Select 1 From Dual en Oracle” en Oracle,  “select 1 from sysibm.sysdummy1”. Todas deben devolver el número entero 1
* Pings a todos los servicios externos e internos involucrados.
* Acceso y validez a certificados.
* Accesos a carpetas/archivos estáticos declarados en el archivo de configuración y pasados por linea de comando.
* Capacidad de enviar Mails enviando a alguna casilla configurada en el archivo de configuración para verificar acceso a SMTP.

Dicho modo es importante que se ejecute con el mismo usuario que se ejecutará en el ambiente, ya que se testearán los accesos a recursos del mismo, por esta razón se deberia ejecurar con Ctrl-M como un proceso esporádico pero con un parámetro extra en el ejecutable del batch que indique que es en modo diagnóstico.

**Ejemplos:**  
Con modo especial:
```sh
\>ProcesarPagos -inputfolder=c:\temp -outputfilepath=c:\temp\salida.txt -modo=diagnostico
```

Con flag:
```sh
\>ProcesarPagos -inputfolder=c:\temp -outputfilepath=c:\temp\salida.txt -d
```
