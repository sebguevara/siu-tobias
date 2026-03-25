# toba-punto-montaje-factory

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
PuntoMontaje   
PuntoMontaje
  * [toba_pm_a_registro](https://documentacion.siu.edu.ar/toba/api/classes/toba-pm-a-registro.html)
  * [toba_punto_montaje](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje.html)
  * [toba_punto_montaje_autoload](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-autoload.html)
  * [toba_punto_montaje_factory](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html)
  * [toba_punto_montaje_pers](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-pers.html)
  * [toba_punto_montaje_proyecto](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-proyecto.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_punto_montaje_factory
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#sec-method-summary) |  toba_punto_montaje_factory Ubicada en php/lib/puntos_montaje/toba_punto_montaje_factory.php [line 8]    
  
  
---  
Métodos Propios
| static mixed |  [ construir](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#mixed "details")()  |   
---|---|---|---  
| static \toba_punto_montaje |  [ construir_indefinido](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#\\toba_punto_montaje "details")()  |   
| static \toba_punto_montaje_pers |  [ construir_pers](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#\\toba_punto_montaje_pers "details")()  |   
| static \toba_punto_montaje_proyecto |  [ construir_proyecto](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#\\toba_punto_montaje_proyecto "details")()  |   
| static mixed |  [ init_punto_generico](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#mixed "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#method_construir)
static method construir [línea 14] 
  

|  `static mixed construir(                                                                       array                     registro                                                 )             `  
---  
  

Construye un punto de montaje a partir de un registro en la tabla puntos de montaje
Parámetros:  
array |  registro:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#method_construir_indefinido)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) static method construir_indefinido [línea 52] 
  

|  `static \toba_punto_montaje construir_indefinido(                                                                       array                     registro                                                 )             `  
---  
  

Construye un PM generico
Parámetros:  
array |  registro:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#method_construir_pers)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) static method construir_pers [línea 77] 
  

|  `static \toba_punto_montaje_pers construir_pers(                                                                       array                     registro                                                 )             `  
---  
  

Construye un PM de personalizacion
Parámetros:  
array |  registro:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#method_construir_proyecto)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) static method construir_proyecto [línea 64] 
  

|  `static \toba_punto_montaje_proyecto construir_proyecto(                                                                       array                     registro                                                 )             `  
---  
  

Construye un PM de proyecto
Parámetros:  
array |  registro:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html#method_init_punto_generico)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) static method init_punto_generico [línea 35] 
  

|  `static mixed init_punto_generico(                                                                       \toba_punto_montaje                     punto                     ,                                                           array                     registro                                                 )             `  
---  
  

Inicializa los valores comunes entre los distintos tipos de punto
Parámetros:  
\toba_punto_montaje |  punto:  |   
---|---|---  
array |  registro:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-punto-montaje-factory.html)
  *[toba_pm_a_registro]: \toba_pm_a_registro
  *[toba_punto_montaje]: \toba_punto_montaje
  *[toba_punto_montaje_autoload]: \toba_punto_montaje_autoload
  *[toba_punto_montaje_factory]: \toba_punto_montaje_factory
  *[toba_punto_montaje_pers]: \toba_punto_montaje_pers
  *[toba_punto_montaje_proyecto]: \toba_punto_montaje_proyecto
