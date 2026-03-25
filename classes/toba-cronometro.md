# toba-cronometro

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html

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
# toba_cronometro
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#sec-method-summary) |  toba_cronometro Ubicada en php/nucleo/lib/toba_cronometro.php [line 12]    
  
  
---  
Métodos Propios
|  mixed |  [__construct ](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#__construct "details")()  |   
---|---|---|---  
|  mixed |  [get_marcas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#get_marcas "details")()  |   
|  mixed |  [marcar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#marcar "details")()  |   
|  mixed |  [registrar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#registrar "details")()  |   
|  float |  [tiempo_acumulado ](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#tiempo_acumulado "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#method___construct)
__construct [línea 18]
  

|  `mixed __construct(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#method_get_marcas)
get_marcas [línea 59]
  

|  `mixed get_marcas(         )`  
---  
  

Retorna la marcas en un arreglo
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#method_marcar)
marcar [línea 39]
  

|  `mixed marcar(                                                      mixed                 nombre                ,                                              [mixed                 nivel = "item" ]                                    )`  
---  
  

Guarda una marca en la línea de tiempo
Parámetros:  
mixed |  nombre:  |   
---|---|---  
mixed |  nivel:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#method_registrar)
registrar [línea 77]
  

|  `mixed registrar(                                                      mixed                 proyecto                ,                                              mixed                 solicitud                                    )`  
---  
  

Guardar el la base las marcas del CRONOMETRO
Parámetros:  
mixed |  proyecto:  |   
---|---|---  
mixed |  solicitud:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html#method_tiempo_acumulado)
tiempo_acumulado [línea 51]
  

|  `float tiempo_acumulado(         )`  
---  
  

Calcula el tiempo enntre la primer y última marca registrada
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-cronometro.html)
  *[toba_basic_logger]: \toba_basic_logger
  *[toba_asercion]: \toba_asercion
  *[toba_cronometro]: \toba_cronometro
  *[toba_logger]: \toba_logger
  *[toba_logger_rdi]: \toba_logger_rdi
  *[toba_logger_ws]: \toba_logger_ws
