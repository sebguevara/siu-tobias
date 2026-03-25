# toba_aplicacion_comando

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_comando.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/wiki/trac/toba/wiki/WikiStart.html "Navegar hacia la documentación WIKI") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Modelo   
Modelo
  * [toba_aplicacion_comando](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_comando.html)
  * [toba_aplicacion_modelo](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_modelo.html)
  * [toba_aplicacion_comando_base](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_comando_base.html)
  * [toba_aplicacion_modelo_base](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_modelo_base.html)
  * [toba_modelo_catalogo](https://documentacion.siu.edu.ar/toba/api/classes/toba_modelo_catalogo.html)
  * [toba_modelo_instalacion](https://documentacion.siu.edu.ar/toba/api/classes/toba_modelo_instalacion.html)
  * [toba_modelo_instancia](https://documentacion.siu.edu.ar/toba/api/classes/toba_modelo_instancia.html)
  * [toba_modelo_nucleo](https://documentacion.siu.edu.ar/toba/api/classes/toba_modelo_nucleo.html)
  * [toba_modelo_pms](https://documentacion.siu.edu.ar/toba/api/classes/toba_modelo_pms.html)
  * [toba_modelo_proyecto](https://documentacion.siu.edu.ar/toba/api/classes/toba_modelo_proyecto.html)
  * [toba_modelo_rest](https://documentacion.siu.edu.ar/toba/api/classes/toba_modelo_rest.html)
  * [toba_modelo_servicio_web](https://documentacion.siu.edu.ar/toba/api/classes/toba_modelo_servicio_web.html)
  * [toba_modelo_soap](https://documentacion.siu.edu.ar/toba/api/classes/toba_modelo_soap.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_aplicacion_comando
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_comando.html#sec-method-summary) |  Array  
| toba_aplicacion_comando Ubicada en php/modelo/aplicacion/toba_aplicacion_comando.php [line 8]    
  
  
---  
Métodos Propios
|  void |  [opcion__instalar ](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_comando.html#opcion__instalar "details")()  |   
---|---|---|---  
|  void |  [opcion__migrar ](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_comando.html#opcion__migrar "details")()  |   
|  void |  [set_entorno ](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_comando.html#set_entorno "details")()  |   
  

opcion__instalar [línea 17]
  

|  ` opcion__instalar(                                                                       $parametros                                    )`  
---  
  

Toba y los metadatos del proyecto ya están instalados La aplicación puede definir la fuente de datos, crear su estructura y cargarle un set de datos específico
Parámetros:  
|  $parametros:  |   
---|---|---  
  
  
  
  
  

opcion__migrar [línea 22]
  

|  ` opcion__migrar(                                                                       $parametros                                    )`  
---  
  

Ejecuta todos los pasos de migración necesarios para actualizar la estructura y migrar los datos (y posiblemente algo más fuera de la fuente de datos)
Parámetros:  
|  $parametros:  |   
---|---|---  
  
  
  
  
  

set_entorno [línea 11]
  

|  ` set_entorno(                                                                       $manejador_interface                ,                                              \toba_aplicacion_modelo[](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_modelo.html)                 $modelo                                    )`  
---  
  

Parámetros:  
|  $manejador_interface:  |   
---|---|---  
[\toba_aplicacion_modelo](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_modelo.html) |  $modelo:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba_aplicacion_comando.html)
