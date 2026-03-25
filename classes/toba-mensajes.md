# toba-mensajes

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Fuentes   
Fuentes
  * [toba_admin_fuentes](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html)
  * [toba_auditoria_tablas_postgres](https://documentacion.siu.edu.ar/toba/api/classes/toba-auditoria-tablas-postgres.html)
  * [toba_db](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html)
  * [toba_fuente_datos](https://documentacion.siu.edu.ar/toba/api/classes/toba-fuente-datos.html)
  * [toba_info_relacion_entre_tablas](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html)
  * [toba_mensajes](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html)

Drivers
  * [toba_db_informix](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-informix.html)
  * [toba_db_mysql](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-mysql.html)
  * [toba_db_odbc](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-odbc.html)
  * [toba_db_postgres7](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-postgres7.html)
  * [toba_db_sqlserver](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-sqlserver.html)

ParsersErrores
  * [toba_parser_error_db](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html)
  * [toba_parser_error_db_postgres7](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_mensajes
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#sec-method-summary) |  toba_mensajes Ubicada en php/nucleo/lib/toba_mensajes.php [line 8]    
  
  
---  
Métodos Propios
|  mixed |  [get ](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#get "details")()  |   
---|---|---|---  
|  mixed |  [get_componente ](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#get_componente "details")()  |   
|  mixed |  [get_operacion_actual ](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#get_operacion_actual "details")()  |   
|  mixed |  [get_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#get_proyecto "details")()  |   
|  mixed |  [get_toba ](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#get_toba "details")()  |   
|  mixed |  [parsear_parametros ](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#parsear_parametros "details")()  |   
|  mixed |  [set_fuente_ini ](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#set_fuente_ini "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#method_get)
get [línea 28]
  

|  `mixed get(                                                      mixed                 indice                ,                                              [mixed                 parametros = null ]                                    )`  
---  
  

Obtiene un mensaje global del proyecto, si no lo encuentra escala buscando el mensaje en el mismo framework
Parámetros:  
mixed |  indice:  |   
---|---|---  
mixed |  parametros:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#method_get_componente)
get_componente [línea 80]
  

|  `mixed get_componente(                                                      mixed                 objeto                ,                                              mixed                 indice                ,                                              [mixed                 parametros = null ]                                    )`  
---  
  

Retorna un mensaje asociado a un componente específico
Parámetros:  
mixed |  objeto:  |   
---|---|---  
mixed |  indice:  |   
mixed |  parametros:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#method_get_operacion_actual)
get_operacion_actual [línea 99]
  

|  `mixed get_operacion_actual(         )`  
---  
  

Retorna el mensaje de ayuda de la operación actual
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#method_get_proyecto)
get_proyecto [línea 61]
  

|  `mixed get_proyecto(                                                      mixed                 indice                ,                                              [mixed                 parametros = null ]                                    )`  
---  
  

Obtiene un mensaje global del proyecto
Parámetros:  
mixed |  indice:  |   
---|---|---  
mixed |  parametros:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#method_get_toba)
get_toba [línea 42]
  

|  `mixed get_toba(                                                      mixed                 indice                ,                                              [mixed                 parametros = null ]                                    )`  
---  
  

Obtiene un mensaje global del framework Esto es para errores genericos del motor, etc
Parámetros:  
mixed |  indice:  |   
---|---|---  
mixed |  parametros:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#method_parsear_parametros)
parsear_parametros [línea 115]
  

|  `mixed parsear_parametros(                                                      mixed                 mensaje                ,                                              mixed                 parametros                                    )`  
---  
  

Si el mensaje fue definido con comodines (%numero%) Estos pueden ser reemplazados por valores provistos en la llamada
Parámetros:  
mixed |  mensaje:  |   
---|---|---  
mixed |  parametros:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html#method_set_fuente_ini)
set_fuente_ini [línea 16]
  

|  `mixed set_fuente_ini(                                                      string                 path                                    )`  
---  
  

Los mensajes al usuario saldrán del archivo .ini indicado
Parámetros:  
string |  path:  |   
---|---|---  
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html)
  *[toba_admin_fuentes]: \toba_admin_fuentes
  *[toba_auditoria_tablas_postgres]: \toba_auditoria_tablas_postgres
  *[toba_db]: \toba_db
  *[toba_fuente_datos]: \toba_fuente_datos
  *[toba_info_relacion_entre_tablas]: \toba_info_relacion_entre_tablas
  *[toba_mensajes]: \toba_mensajes
  *[toba_db_informix]: \toba_db_informix
  *[toba_db_mysql]: \toba_db_mysql
  *[toba_db_odbc]: \toba_db_odbc
  *[toba_db_postgres7]: \toba_db_postgres7
  *[toba_db_sqlserver]: \toba_db_sqlserver
  *[toba_parser_error_db]: \toba_parser_error_db
  *[toba_parser_error_db_postgres7]: \toba_parser_error_db_postgres7
