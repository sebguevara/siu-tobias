# toba-admin-fuentes

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html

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
# toba_admin_fuentes
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html#sec-method-summary) |  toba_admin_fuentes Ubicada en php/nucleo/lib/toba_admin_fuentes.php [line 6]    
  
  
---  
Métodos Propios
| static string |  [ get_fuente_predeterminada](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html#string "details")()  |   
---|---|---|---  
| static \toba_admin_fuentes |  [ instancia](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html#\\toba_admin_fuentes "details")()  |   
|  \toba_fuente_datos |  [get_fuente ](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html#get_fuente "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html#method_get_fuente_predeterminada)
static method get_fuente_predeterminada [línea 35] 
  

|  `static string get_fuente_predeterminada(                                                                       bool                     obligatorio  = false ]                    ,                                                           string                     proyecto  = null ]                                                )             `  
---  
  

Retorna el nombre de la fuente marcada en el editor como predeterminada
Parámetros:  
bool |  obligatorio:  |   
---|---|---  
string |  proyecto:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html#method_instancia)
static method instancia [línea 14] 
  

|  `static \toba_admin_fuentes instancia(             )             `  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html#method_get_fuente)
get_fuente [línea 50]
  

|  `\toba_fuente_datos get_fuente(                                                      string                 id                ,                                              [string                 proyecto = null ]                                    )`  
---  
  

Retorna una fuente de datos
Parámetros:  
string |  id:  |   
---|---|---  
string |  proyecto:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html)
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
