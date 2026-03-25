# toba-asercion

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Debug   
Debug
  * [toba_basic_logger](https://documentacion.siu.edu.ar/toba/api/classes/toba-basic-logger.html)
  * [toba_asercion](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html)
  * [toba_cronometro](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html)
  * [toba_logger](https://documentacion.siu.edu.ar/toba/api/classes/toba-logger.html)
  * [toba_logger_rdi](https://documentacion.siu.edu.ar/toba/api/classes/toba-logger-rdi.html)
  * [toba_logger_ws](https://documentacion.siu.edu.ar/toba/api/classes/toba-logger-ws.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_asercion
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#sec-method-summary) |  toba_asercion Ubicada en php/lib/toba_asercion.php [line 8]    
  
  
---  
Métodos Propios
| static mixed |  [ arrays_igual_largo](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#mixed "details")()  |   
---|---|---|---  
| static mixed |  [ error](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#mixed "details")()  |   
| static mixed |  [ es_array](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#mixed "details")()  |   
| static mixed |  [ es_array_dimension](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#mixed "details")()  |   
| static mixed |  [ es_array_o_null](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#mixed "details")()  |   
| static mixed |  [ es_objeto](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#mixed "details")()  |   
| static mixed |  [ no_es_nulo](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#mixed "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#method_arrays_igual_largo)
static method arrays_igual_largo [línea 35] 
  

|  `static mixed arrays_igual_largo(                                                                       mixed                     array_1                     ,                                                           mixed                     array_2                     ,                                                           mixed                     texto  = "ATENCION, los arrays no tienen el mismo tamaño" ]                                                )             `  
---  
  

Parámetros:  
mixed |  array_1:  |   
---|---|---  
mixed |  array_2:  |   
mixed |  texto:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#method_error)
static method error [línea 66] 
  

|  `static mixed error(                                                                       mixed                     texto                                                 )             `  
---  
  

Parámetros:  
mixed |  texto:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#method_es_array)
static method es_array [línea 24] 
  

|  `static mixed es_array(                                                                       mixed                     array                     ,                                                           mixed                     texto  = "ATENCION, el elemento no es un ARRAY" ]                    ,                                                           mixed                     en_lugar_de  = false ]                                                )             `  
---  
  

Parámetros:  
mixed |  array:  |   
---|---|---  
mixed |  texto:  |   
mixed |  en_lugar_de:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#method_es_array_dimension)
static method es_array_dimension [línea 44] 
  

|  `static mixed es_array_dimension(                                                                       mixed                     array                     ,                                                           mixed                     dimension                     ,                                                           mixed                     texto  = "ERROR: " ]                                                )             `  
---  
  

Parámetros:  
mixed |  array:  |   
---|---|---  
mixed |  dimension:  |   
mixed |  texto:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#method_es_array_o_null)
static method es_array_o_null [línea 56] 
  

|  `static mixed es_array_o_null(                                                                       mixed                     array                     ,                                                           mixed                     texto  = "ATENCION, el elemento no es un ARRAY y no es NULO" ]                                                )             `  
---  
  

Parámetros:  
mixed |  array:  |   
---|---|---  
mixed |  texto:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#method_es_objeto)
static method es_objeto [línea 17] 
  

|  `static mixed es_objeto(                                                                       mixed                     instancia                     ,                                                           mixed                     texto  = "ATENCION, el elemento no es un OBJETO" ]                                                )             `  
---  
  

Parámetros:  
mixed |  instancia:  |   
---|---|---  
mixed |  texto:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html#method_no_es_nulo)
static method no_es_nulo [línea 10] 
  

|  `static mixed no_es_nulo(                                                                       mixed                     variable                     ,                                                           mixed                     texto  = "ATENCION, el elemento es NULO" ]                                                )             `  
---  
  

Parámetros:  
mixed |  variable:  |   
---|---|---  
mixed |  texto:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-asercion.html)
  *[toba_basic_logger]: \toba_basic_logger
  *[toba_asercion]: \toba_asercion
  *[toba_cronometro]: \toba_cronometro
  *[toba_logger]: \toba_logger
  *[toba_logger_rdi]: \toba_logger_rdi
  *[toba_logger_ws]: \toba_logger_ws
