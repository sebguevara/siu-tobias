# toba-ap-tabla

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Persistencia   
Persistencia
  * [toba_ap_relacion](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion.html)
  * [toba_ap_tabla](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html)
  * [toba_ap_relacion_db](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html)
  * [toba_ap_tabla_db](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla-db.html)
  * [toba_ap_tabla_db_mt](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla-db-mt.html)
  * [toba_ap_tabla_db_s](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla-db-s.html)
  * [toba_datos_busqueda](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html)
  * [toba_datos_relacion](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html)
  * [toba_relacion_entre_tablas](https://documentacion.siu.edu.ar/toba/api/classes/toba-relacion-entre-tablas.html)
  * [toba_tipo_datos](https://documentacion.siu.edu.ar/toba/api/classes/toba-tipo-datos.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_ap_tabla
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#sec-method-summary) |  Array  
| toba_ap_tabla Ubicada en php/nucleo/componentes/persistencia/toba_ap.php [line 6]    
  
  
---  
Métodos Propios
|  mixed |  [activar_modificacion_clave ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#activar_modificacion_clave "details")()  |   
---|---|---|---  
|  bool |  [cargar_por_clave ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#cargar_por_clave "details")()  |   
|  array |  [completar_campos_externos_fila ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#completar_campos_externos_fila "details")()  |   
|  int |  [sincronizar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#sincronizar "details")()  |   
|  int |  [sincronizar_actualizados ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#sincronizar_actualizados "details")()  |   
|  int |  [sincronizar_eliminados ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#sincronizar_eliminados "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#method_activar_modificacion_clave)
activar_modificacion_clave [línea 19]
  

|  `mixed activar_modificacion_clave(         )`  
---  
  

Permite que las modificaciones puedan cambiar las claves de una fila
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#method_cargar_por_clave)
cargar_por_clave [línea 26]
  

|  `bool cargar_por_clave(                                                      array                 clave                                    )`  
---  
  

Obtiene del medio un conjunto de datos a partir de una definición de sus campos clave
Parámetros:  
array |  clave:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#method_completar_campos_externos_fila)
completar_campos_externos_fila [línea 14]
  

|  `array completar_campos_externos_fila(                                                      array                 fila                ,                                              [string                 evento = null ]                                    )`  
---  
  

Mecanismo de recuperación de valores para las columnas externas.
Parámetros:  
array |  fila:  |   
---|---|---  
string |  evento:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#method_sincronizar)
sincronizar [línea 32]
  

|  `int sincronizar(         )`  
---  
  

Sincroniza los cambios en la tabla con el medio de persistencia
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#method_sincronizar_actualizados)
sincronizar_actualizados [línea 38]
  

|  `int sincronizar_actualizados(         )`  
---  
  

Sincroniza los cambios que suponen inserts o updates
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html#method_sincronizar_eliminados)
sincronizar_eliminados [línea 44]
  

|  `int sincronizar_eliminados(         )`  
---  
  

Sincroniza los cambios que suponen eliminaciones
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-tabla.html)
  *[toba_ap_relacion]: \toba_ap_relacion
  *[toba_ap_tabla]: \toba_ap_tabla
  *[toba_ap_relacion_db]: \toba_ap_relacion_db
  *[toba_ap_tabla_db]: \toba_ap_tabla_db
  *[toba_ap_tabla_db_mt]: \toba_ap_tabla_db_mt
  *[toba_ap_tabla_db_s]: \toba_ap_tabla_db_s
  *[toba_datos_busqueda]: \toba_datos_busqueda
  *[toba_datos_relacion]: \toba_datos_relacion
  *[toba_relacion_entre_tablas]: \toba_relacion_entre_tablas
  *[toba_tipo_datos]: \toba_tipo_datos
