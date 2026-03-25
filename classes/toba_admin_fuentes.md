# toba_admin_fuentes

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba_admin_fuentes.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/wiki/trac/toba/wiki/WikiStart.html "Navegar hacia la documentación WIKI") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Fuentes   
Fuentes
  * [toba_admin_fuentes](https://documentacion.siu.edu.ar/toba/api/classes/toba_admin_fuentes.html)
  * [toba_auditoria_tablas_postgres](https://documentacion.siu.edu.ar/toba/api/classes/toba_auditoria_tablas_postgres.html)
  * [toba_db](https://documentacion.siu.edu.ar/toba/api/classes/toba_db.html)
  * [toba_dba](https://documentacion.siu.edu.ar/toba/api/classes/toba_dba.html)
  * [toba_fuente_datos](https://documentacion.siu.edu.ar/toba/api/classes/toba_fuente_datos.html)
  * [toba_info_relacion_entre_tablas](https://documentacion.siu.edu.ar/toba/api/classes/toba_info_relacion_entre_tablas.html)
  * [toba_mensajes](https://documentacion.siu.edu.ar/toba/api/classes/toba_mensajes.html)

Drivers
  * [toba_db_informix](https://documentacion.siu.edu.ar/toba/api/classes/toba_db_informix.html)
  * [toba_db_mysql](https://documentacion.siu.edu.ar/toba/api/classes/toba_db_mysql.html)
  * [toba_db_odbc](https://documentacion.siu.edu.ar/toba/api/classes/toba_db_odbc.html)
  * [toba_db_postgres7](https://documentacion.siu.edu.ar/toba/api/classes/toba_db_postgres7.html)
  * [toba_db_sqlserver](https://documentacion.siu.edu.ar/toba/api/classes/toba_db_sqlserver.html)

ParsersErrores
  * [toba_parser_error_db](https://documentacion.siu.edu.ar/toba/api/classes/toba_parser_error_db.html)
  * [toba_parser_error_db_postgres7](https://documentacion.siu.edu.ar/toba/api/classes/toba_parser_error_db_postgres7.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_admin_fuentes
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba_admin_fuentes.html#sec-method-summary) |  toba_admin_fuentes Ubicada en php/nucleo/lib/toba_admin_fuentes.php [line 6]    
  
  
---  
Métodos Propios
| static string |  [ get_fuente_predeterminada](https://documentacion.siu.edu.ar/toba/api/classes/toba_admin_fuentes.html#string "details")()  |   
---|---|---|---  
| static [\toba_admin_fuentes](https://documentacion.siu.edu.ar/toba/api/classes/toba_admin_fuentes.html) |  [ instancia](https://documentacion.siu.edu.ar/toba/api/classes/toba_admin_fuentes.html#<a%20href="../classes/toba_admin_fuentes.html">\\toba_admin_fuentes</a> "details")()  |   
|  \toba_fuente_datos |  [get_fuente ](https://documentacion.siu.edu.ar/toba/api/classes/toba_admin_fuentes.html#get_fuente "details")()  |   
  

static method get_fuente_predeterminada [línea 35] 
  

|  `static string get_fuente_predeterminada(                                                                       boolean                     $obligatorio  = false ]                    ,                                                           string                     $proyecto  = null ]                                                )             `  
---  
  

Retorna el nombre de la fuente marcada en el editor como predeterminada
Parámetros:  
boolean |  $obligatorio:  |   
---|---|---  
string |  $proyecto:  |   
  
  
  
  
  
  

static method instancia [línea 14] 
  

|  `static \toba_admin_fuentes[](https://documentacion.siu.edu.ar/toba/api/classes/toba_admin_fuentes.html) instancia(             )             `  
---  
  

  
  
  
  
  

get_fuente [línea 50]
  

|  `\toba_fuente_datos[](https://documentacion.siu.edu.ar/toba/api/classes/toba_fuente_datos.html) get_fuente(                                                      string                 $id                ,                                              [string                 $proyecto = null ]                                    )`  
---  
  

Retorna una fuente de datos
Parámetros:  
string |  $id:  |   
---|---|---  
string |  $proyecto:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba_admin_fuentes.html)
