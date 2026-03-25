# toba_asercion

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/wiki/trac/toba/wiki/WikiStart.html "Navegar hacia la documentación WIKI") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Debug   
Debug
  * [toba_asercion](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html)
  * [toba_cronometro](https://documentacion.siu.edu.ar/toba/api/classes/toba_cronometro.html)
  * [toba_logger](https://documentacion.siu.edu.ar/toba/api/classes/toba_logger.html)
  * [toba_logger_rdi](https://documentacion.siu.edu.ar/toba/api/classes/toba_logger_rdi.html)
  * [toba_logger_ws](https://documentacion.siu.edu.ar/toba/api/classes/toba_logger_ws.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_asercion
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html#sec-method-summary) |  toba_asercion Ubicada en php/lib/toba_asercion.php [line 8]    
  
  
---  
Métodos Propios
| static void |  [ arrays_igual_largo](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html "details")()  |   
---|---|---|---  
| static void |  [ error](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html "details")()  |   
| static void |  [ es_array](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html "details")()  |   
| static void |  [ es_array_dimension](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html "details")()  |   
| static void |  [ es_array_o_null](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html "details")()  |   
| static void |  [ es_objeto](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html "details")()  |   
| static void |  [ no_es_nulo](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html "details")()  |   
  

static method arrays_igual_largo [línea 35] 
  

|  `static  arrays_igual_largo(                                                                                            $array_1                     ,                                                                                $array_2                     ,                                                                                $texto  = "ATENCION, los arrays no tienen el mismo tamaño" ]                                                )             `  
---  
  

Parámetros:  
|  $array_1:  |   
---|---|---  
|  $array_2:  |   
|  $texto:  |   
  
  
  
  
  

static method error [línea 66] 
  

|  `static  error(                                                                                            $texto                                                 )             `  
---  
  

Parámetros:  
|  $texto:  |   
---|---|---  
  
  
  
  
  

static method es_array [línea 24] 
  

|  `static  es_array(                                                                                            $array                     ,                                                                                $texto  = "ATENCION, el elemento no es un ARRAY" ]                    ,                                                                                $en_lugar_de  = false ]                                                )             `  
---  
  

Parámetros:  
|  $array:  |   
---|---|---  
|  $texto:  |   
|  $en_lugar_de:  |   
  
  
  
  
  

static method es_array_dimension [línea 44] 
  

|  `static  es_array_dimension(                                                                                            $array                     ,                                                                                $dimension                     ,                                                                                $texto  = "ERROR: " ]                                                )             `  
---  
  

Parámetros:  
|  $array:  |   
---|---|---  
|  $dimension:  |   
|  $texto:  |   
  
  
  
  
  

static method es_array_o_null [línea 56] 
  

|  `static  es_array_o_null(                                                                                            $array                     ,                                                                                $texto  = "ATENCION, el elemento no es un ARRAY y no es NULO" ]                                                )             `  
---  
  

Parámetros:  
|  $array:  |   
---|---|---  
|  $texto:  |   
  
  
  
  
  

static method es_objeto [línea 17] 
  

|  `static  es_objeto(                                                                                            $instancia                     ,                                                                                $texto  = "ATENCION, el elemento no es un OBJETO" ]                                                )             `  
---  
  

Parámetros:  
|  $instancia:  |   
---|---|---  
|  $texto:  |   
  
  
  
  
  

static method no_es_nulo [línea 10] 
  

|  `static  no_es_nulo(                                                                                            $variable                     ,                                                                                $texto  = "ATENCION, el elemento es NULO" ]                                                )             `  
---  
  

Parámetros:  
|  $variable:  |   
---|---|---  
|  $texto:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba_asercion.html)
