# toba-manejador-procesos

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Varios   
Varios
  * [toba_abm](https://documentacion.siu.edu.ar/toba/api/classes/toba-abm.html)
  * [toba_clase_datos](https://documentacion.siu.edu.ar/toba/api/classes/toba-clase-datos.html)
  * [toba_clase_php](https://documentacion.siu.edu.ar/toba/api/classes/toba-clase-php.html)
  * [toba_editor_archivos](https://documentacion.siu.edu.ar/toba/api/classes/toba-editor-archivos.html)
  * [toba_editor_texto](https://documentacion.siu.edu.ar/toba/api/classes/toba-editor-texto.html)
  * [toba_encriptador](https://documentacion.siu.edu.ar/toba/api/classes/toba-encriptador.html)
  * [toba_extractor_clases](https://documentacion.siu.edu.ar/toba/api/classes/toba-extractor-clases.html)
  * [toba_ini](https://documentacion.siu.edu.ar/toba/api/classes/toba-ini.html)
  * [toba_manejador_archivos](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-archivos.html)
  * [toba_manejador_procesos](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html)
  * [toba_manejador_tabs](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-tabs.html)
  * [toba_nodo_basico](https://documentacion.siu.edu.ar/toba/api/classes/toba-nodo-basico.html)
  * [toba_parser_ayuda](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-ayuda.html)
  * [toba_sincronizador_archivos](https://documentacion.siu.edu.ar/toba/api/classes/toba-sincronizador-archivos.html)
  * [toba_svn](https://documentacion.siu.edu.ar/toba/api/classes/toba-svn.html)
  * [toba_texto](https://documentacion.siu.edu.ar/toba/api/classes/toba-texto.html)
  * [toba_xml](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml.html)
  * [toba_xml_tablas](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_manejador_procesos
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#sec-method-summary) |  toba_manejador_procesos Ubicada en php/contrib/lib/toba_manejador_procesos.php [line 7]    
  
  
---  
Métodos Propios
| static int |  [ background](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#int "details")()  |   
---|---|---|---  
| static \type |  [ buscar_pids](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#\\type "details")()  |   
| static string |  [ crear_identificador](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#string "details")()  |   
| static int |  [ ejecutar](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#int "details")()  |   
| static bool |  [ is_running](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#bool "details")()  |   
| static bool |  [ kill](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#bool "details")()  |   
| static mixed |  [ quitar_identificador](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#mixed "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#method_background)
static method background [línea 14] 
  

|  `static int background(                                                                       string                     command                                                 )             `  
---  
  

Ejecuta un comando en background
Parámetros:  
string |  command:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#method_buscar_pids)
static method buscar_pids [línea 53] 
  

|  `static \type buscar_pids(                                                                       \type                     match                                                 )             `  
---  
  

Busca PIDs que concuerden con el criterio indicado
Parámetros:  
\type |  match:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#method_crear_identificador)
static method crear_identificador [línea 66] 
  

|  `static string crear_identificador(                                                                       mixed                     id                                                 )             `  
---  
  

Genera un identificador
Parámetros:  
mixed |  id:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#method_ejecutar)
static method ejecutar [línea 177] 
  

|  `static int ejecutar(                                                                       string                     cmd                     ,                                                           string                     stdout                     ,                                                           string                     stderr                                                 )             `  
---  
  

Ejecuta un comando especifico redireccionando la salida de consola
Parámetros:  
string |  cmd:  |   
---|---|---  
string |  stdout:  |   
string |  stderr:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#method_is_running)
static method is_running [línea 27] 
  

|  `static bool is_running(                                                                       int                     PID                                                 )             `  
---  
  

Determina si existe en ejecucion un proceso con el PID dado
Parámetros:  
int |  PID:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#method_kill)
static method kill [línea 40] 
  

|  `static bool kill(                                                                       int                     PID                                                 )             `  
---  
  

Mata el proceso que tenga el PID indicado
Parámetros:  
int |  PID:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html#method_quitar_identificador)
static method quitar_identificador [línea 75] 
  

|  `static mixed quitar_identificador(                                                                       mixed                     cadena                                                 )             `  
---  
  

Parámetros:  
mixed |  cadena:  |   
---|---|---  
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html)
  *[toba_abm]: \toba_abm
  *[toba_clase_datos]: \toba_clase_datos
  *[toba_clase_php]: \toba_clase_php
  *[toba_editor_archivos]: \toba_editor_archivos
  *[toba_editor_texto]: \toba_editor_texto
  *[toba_encriptador]: \toba_encriptador
  *[toba_extractor_clases]: \toba_extractor_clases
  *[toba_ini]: \toba_ini
  *[toba_manejador_archivos]: \toba_manejador_archivos
  *[toba_manejador_procesos]: \toba_manejador_procesos
  *[toba_manejador_tabs]: \toba_manejador_tabs
  *[toba_nodo_basico]: \toba_nodo_basico
  *[toba_parser_ayuda]: \toba_parser_ayuda
  *[toba_sincronizador_archivos]: \toba_sincronizador_archivos
  *[toba_svn]: \toba_svn
  *[toba_texto]: \toba_texto
  *[toba_xml]: \toba_xml
  *[toba_xml_tablas]: \toba_xml_tablas
