# toba-parser-error-db

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html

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
# toba_parser_error_db
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#sec-method-summary) |  toba_parser_error_db Ubicada en php/lib/db/toba_parser_error_db.php [line 7]    
  
  
---  
Métodos Propios
|  mixed |  [__construct ](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#__construct "details")()  |   
---|---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  string |  [get_accion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#get_accion "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  \toba_db |  [get_conexion_extra ](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#get_conexion_extra "details")()  |   
|  mixed |  [parsear ](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#parsear "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#method___construct)
__construct [línea 9]
  

|  `mixed __construct(                                                      [mixed                 id = null ]                ,                                              [mixed                 proyecto = null ]                                    )`  
---  
  

Parámetros:  
mixed |  id:  |   
---|---|---  
mixed |  proyecto:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#method_get_accion)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) get_accion [línea 32]
  

|  `string get_accion(                                                      string                 sql                                    )`  
---  
  

Retorna un verbo asociado a la acción (actualizando, insertando, borrando)
Parámetros:  
string |  sql:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#method_get_conexion_extra)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) get_conexion_extra [línea 19]
  

|  `\toba_db get_conexion_extra(         )`  
---  
  

Para poder leer los metadatos de postgres se necesita hacer una conexión extra a la base ya que la original tiene el error aguardando una resolución (por ejemplo en una transacción)
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html#method_parsear)
parsear [línea 51]
  

|  `mixed parsear(                                                      mixed                 sql                ,                                              mixed                 sqlstate                ,                                              mixed                 mensaje                                    )`  
---  
  

Parámetros:  
mixed |  sql:  |   
---|---|---  
mixed |  sqlstate:  |   
mixed |  mensaje:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html)
  *[toba_parser_error_db]: \toba_parser_error_db
  *[toba_parser_error_db_postgres7]: \toba_parser_error_db_postgres7
