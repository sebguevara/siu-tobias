# toba_cronometro

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba_cronometro.html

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
# toba_cronometro
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba_cronometro.html#sec-method-summary) |  toba_cronometro Ubicada en php/nucleo/lib/toba_cronometro.php [line 12]    
  
  
---  
Métodos Propios
|  void |  [__construct ](https://documentacion.siu.edu.ar/toba/api/classes/toba_cronometro.html#__construct "details")()  |   
---|---|---|---  
|  void |  [get_marcas ](https://documentacion.siu.edu.ar/toba/api/classes/toba_cronometro.html#get_marcas "details")()  |   
|  void |  [marcar ](https://documentacion.siu.edu.ar/toba/api/classes/toba_cronometro.html#marcar "details")()  |   
|  void |  [registrar ](https://documentacion.siu.edu.ar/toba/api/classes/toba_cronometro.html#registrar "details")()  |   
|  float |  [tiempo_acumulado ](https://documentacion.siu.edu.ar/toba/api/classes/toba_cronometro.html#tiempo_acumulado "details")()  |   
  

__construct [línea 18]
  

|  ` __construct(         )`  
---  
  

  
  
  
  
  

get_marcas [línea 59]
  

|  ` get_marcas(         )`  
---  
  

Retorna la marcas en un arreglo
  
  
  
  
  

marcar [línea 39]
  

|  ` marcar(                                                                       $nombre                ,                                              [                 $nivel = "item" ]                                    )`  
---  
  

Guarda una marca en la línea de tiempo
Parámetros:  
|  $nombre:  |   
---|---|---  
|  $nivel:  |   
  
  
  
  
  

registrar [línea 77]
  

|  ` registrar(                                                                       $proyecto                ,                                                               $solicitud                                    )`  
---  
  

Guardar el la base las marcas del CRONOMETRO
Parámetros:  
|  $proyecto:  |   
---|---|---  
|  $solicitud:  |   
  
  
  
  
  

tiempo_acumulado [línea 51]
  

|  `float tiempo_acumulado(         )`  
---  
  

Calcula el tiempo enntre la primer y última marca registrada
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba_cronometro.html)
