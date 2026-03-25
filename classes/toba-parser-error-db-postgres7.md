# toba-parser-error-db-postgres7

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
ParsersErrores   
ParsersErrores
  * [toba_parser_error_db](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html)
  * [toba_parser_error_db_postgres7](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_parser_error_db_postgres7
Resúmen de la Clase | [Métodos Heredados](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#sec-inherited) | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#sec-method-summary) |  [toba_parser_error_db](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html)  
| toba_parser_error_db_postgres7 Ubicada en php/lib/db/toba_parser_error_db_postgres7.php [line 10]    
  
  
---  
Métodos Heredados
Heredado de **toba_parser_error_db**
> 

[toba_parser_error_db::__construct()](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#method___construct) 

> 

[toba_parser_error_db::get_conexion_extra()](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#method_get_conexion_extra) 

> 

[toba_parser_error_db::get_accion()](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#method_get_accion) 

> 

[toba_parser_error_db::parsear()](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#method_parsear) 
  
---  
  

Métodos Propios
|  array |  [get_comentario_campos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#get_comentario_campos "details")()  |   
---|---|---|---  
|  string |  [get_mensaje_not_null ](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#get_mensaje_not_null "details")()  |   
|  mixed |  [parsear ](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#parsear "details")()  |   
|  mixed |  [set_mostrar_nombres_campos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#set_mostrar_nombres_campos "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#method_get_comentario_campos)
get_comentario_campos [línea 70]
  

|  `array get_comentario_campos(                                                      string                 tabla                ,                                              [array                 posiciones = null ]                                    )`  
---  
  

Recupera los comentarios agregados a los campos a una tabla mediante el comando "COMMENT ON COLUMN tabla_x.campo_x IS 'comentario';" Si un campo no tiene comentario retorna el nombre del mismo.
Parámetros:  
string |  tabla:  |   
---|---|---  
array |  posiciones:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#method_get_mensaje_not_null)
get_mensaje_not_null [línea 362]
  

|  `string get_mensaje_not_null(                                                      string                 accion                ,                                              string                 campo                                    )`  
---  
  

Retorna un mensaje para campos que no deben ser nulos
Parámetros:  
string |  accion:  |   
---|---|---  
string |  campo:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#method_parsear)
parsear [línea 38]
  

|  `mixed parsear(                                                      string                 sql                ,                                              string                 sqlstate                ,                                              string                 mensaje                                    )`  
---  
  

Dispara el parseo de una sql y su mensaje de error, segun el estado que devolvio
Parámetros:  
string |  sql:  |   
---|---|---  
string |  sqlstate:  |   
string |  mensaje:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html#method_set_mostrar_nombres_campos)
set_mostrar_nombres_campos [línea 26]
  

|  `mixed set_mostrar_nombres_campos(                                                      bool                 mostrar                                    )`  
---  
  

En caso que no encuentre el comentario del campo del error, usa su nombre
Parámetros:  
bool |  mostrar:  |   
---|---|---  
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html)
  *[toba_parser_error_db]: \toba_parser_error_db
  *[toba_parser_error_db_postgres7]: \toba_parser_error_db_postgres7
  *[toba_parser_error_db::__construct()]: \toba_parser_error_db::__construct()
  *[toba_parser_error_db::get_conexion_extra()]: \toba_parser_error_db::get_conexion_extra()
  *[toba_parser_error_db::get_accion()]: \toba_parser_error_db::get_accion()
  *[toba_parser_error_db::parsear()]: \toba_parser_error_db::parsear()
