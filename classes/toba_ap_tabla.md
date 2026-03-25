# toba_ap_tabla

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html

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
# toba_ap_tabla
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html#sec-method-summary) |  Array  
| toba_ap_tabla Ubicada en php/nucleo/componentes/persistencia/toba_ap.php [line 6]    
  
  
---  
Métodos Propios
|  void |  [activar_modificacion_clave ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html#activar_modificacion_clave "details")()  |   
---|---|---|---  
|  boolean |  [cargar_por_clave ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html#cargar_por_clave "details")()  |   
|  array |  [completar_campos_externos_fila ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html#completar_campos_externos_fila "details")()  |   
|  integer |  [sincronizar ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html#sincronizar "details")()  |   
|  integer |  [sincronizar_actualizados ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html#sincronizar_actualizados "details")()  |   
|  integer |  [sincronizar_eliminados ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html#sincronizar_eliminados "details")()  |   
  

activar_modificacion_clave [línea 19]
  

|  ` activar_modificacion_clave(         )`  
---  
  

Permite que las modificaciones puedan cambiar las claves de una fila
  
  
  
  
  

cargar_por_clave [línea 26]
  

|  `boolean cargar_por_clave(                                                      array                 $clave                                    )`  
---  
  

Obtiene del medio un conjunto de datos a partir de una definición de sus campos clave
Parámetros:  
array |  $clave:  |   
---|---|---  
  
  
  
  
  

completar_campos_externos_fila [línea 14]
  

|  `array completar_campos_externos_fila(                                                      array                 $fila                ,                                              [string                 $evento = null ]                                    )`  
---  
  

Mecanismo de recuperación de valores para las columnas externas.
Parámetros:  
array |  $fila:  |   
---|---|---  
string |  $evento:  |   
  
  
  
  
  

sincronizar [línea 32]
  

|  `integer sincronizar(         )`  
---  
  

Sincroniza los cambios en la tabla con el medio de persistencia
  
  
  
  
  

sincronizar_actualizados [línea 38]
  

|  `integer sincronizar_actualizados(         )`  
---  
  

Sincroniza los cambios que suponen inserts o updates
  
  
  
  
  

sincronizar_eliminados [línea 44]
  

|  `integer sincronizar_eliminados(         )`  
---  
  

Sincroniza los cambios que suponen eliminaciones
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_tabla.html)
