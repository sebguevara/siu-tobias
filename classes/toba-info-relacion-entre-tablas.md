# toba-info-relacion-entre-tablas

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html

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
# toba_info_relacion_entre_tablas
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html#sec-method-summary) |  toba_info_relacion_entre_tablas Ubicada en php/nucleo/lib/toba_info_relacion_entre_tablas.php [line 6]    
  
  
---  
Métodos Propios
| static mixed |  [ cargar_relaciones](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html#mixed "details")()  |   
---|---|---|---  
| static mixed |  [ get_relacion](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html#mixed "details")()  |   
| static mixed |  [ validar_camino](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html#mixed "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html#method_cargar_relaciones)
static method cargar_relaciones [línea 10] 
  

|  `static mixed cargar_relaciones(                                                                       mixed                     fuente_datos                     ,                                                           mixed                     proyecto  = null ]                                                )             `  
---  
  

Parámetros:  
mixed |  fuente_datos:  |   
---|---|---  
mixed |  proyecto:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html#method_get_relacion)
static method get_relacion [línea 19] 
  

|  `static mixed get_relacion(                                                                       mixed                     tabla_1                     ,                                                           mixed                     tabla_2                     ,                                                           mixed                     fuente_datos  = null ]                    ,                                                           mixed                     proyecto  = null ]                                                )             `  
---  
  

Indica las columnas por las que se relacionan dos tablas de un modelo de datos retorna un array asociativo con un indice por tabla y un array con el listado de columnas en la segunda dimension.
Parámetros:  
mixed |  tabla_1:  |   
---|---|---  
mixed |  tabla_2:  |   
mixed |  fuente_datos:  |   
mixed |  proyecto:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html#method_validar_camino)
static method validar_camino [línea 46] 
  

|  `static mixed validar_camino(                                                                       mixed                     camino                                                 )             `  
---  
  

Controla que un grupo de tablas esten vinculadas por Fks
Parámetros:  
mixed |  camino:  |   
---|---|---  
  
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html)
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
