# toba_ap_relacion

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/wiki/trac/toba/wiki/WikiStart.html "Navegar hacia la documentación WIKI") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Persistencia   
Persistencia
  * [toba_ap_relacion](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion.html)
  * [toba_ap_tabla](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html)
  * [toba_ap_relacion_db](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html)
  * [toba_ap_tabla_db](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla_db.html)
  * [toba_ap_tabla_db_mt](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla_db_mt.html)
  * [toba_ap_tabla_db_s](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla_db_s.html)
  * [toba_datos_busqueda](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html)
  * [toba_datos_relacion](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_relacion.html)
  * [toba_datos_tabla](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_tabla.html)
  * [toba_relacion_entre_tablas](https://documentacion.siu.edu.ar/toba/api/classes/toba_relacion_entre_tablas.html)
  * [toba_tipo_datos](https://documentacion.siu.edu.ar/toba/api/classes/toba_tipo_datos.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_ap_relacion
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion.html#sec-method-summary) |  Array  
| toba_ap_relacion Ubicada en php/nucleo/componentes/persistencia/toba_ap.php [line 56]    
  
  
---  
Métodos Propios
|  boolean |  [cargar_por_clave ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion.html#cargar_por_clave "details")()  |   
---|---|---|---  
|  void |  [eliminar_todo ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion.html#eliminar_todo "details")()  |   
|  void |  [sincronizar ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion.html#sincronizar "details")()  |   
  

cargar_por_clave [línea 63]
  

|  `boolean cargar_por_clave(                                                      array                 $clave                                    )`  
---  
  

Cargar una relación completa a partir de la clave de una de las tablas raiz
Parámetros:  
array |  $clave:  |   
---|---|---  
  
  
  
  
  

eliminar_todo [línea 73]
  

|  ` eliminar_todo(         )`  
---  
  

Elimina del medio de persistencia toda la relación cargada
  
  
  
  
  

sincronizar [línea 68]
  

|  ` sincronizar(         )`  
---  
  

Sincroniza los cambios en la relacion con el medio de persistencia
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion.html)
