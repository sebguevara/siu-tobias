# toba_ap_relacion_db

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html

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
# toba_ap_relacion_db
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#sec-method-summary) |  Implementa interfaces: 
  * toba_ap_relacion

toba_ap_relacion_db Ubicada en php/nucleo/componentes/persistencia/toba_ap_relacion_db.php [line 6]    
  
  
---  
Métodos Propios
|  void |  [__construct ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#__construct "details")()  |   
---|---|---|---  
|  void |  [activar_perfil_de_datos ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#activar_perfil_de_datos "details")()  |   
|  void |  [activar_transaccion ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#activar_transaccion "details")()  |   
|  boolean |  [cargar_con_wheres ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#cargar_con_wheres "details")()  |   
|  boolean |  [cargar_por_clave ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#cargar_por_clave "details")()  |   
|  void |  [desactivar_transaccion ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#desactivar_transaccion "details")()  | Generalmente por que la transaccion la abre/cierra algun proceso de nivel superior  
|  void |  [eliminar_todo ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#eliminar_todo "details")()  |   
|  boolean |  [esta_cargada ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#esta_cargada "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  void |  [evt__post_eliminacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#evt__post_eliminacion "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  void |  [evt__post_sincronizacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#evt__post_sincronizacion "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  void |  [evt__pre_eliminacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#evt__pre_eliminacion "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  void |  [evt__pre_sincronizacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#evt__pre_sincronizacion "details")()  |   
|  array |  [info ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#info "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  void |  [ini ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#ini "details")()  |   
|  void |  [retrasar_constraints ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#retrasar_constraints "details")()  |   
|  void |  [set_lock_optimista ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#set_lock_optimista "details")()  |   
|  void |  [set_usar_trim ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#set_usar_trim "details")()  |   
|  void |  [sincronizar ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html#sincronizar "details")()  |   
  

__construct [línea 15]
  

|  ` __construct(                                                      \toba_datos_relacion[](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_relacion.html)                 $objeto_relacion                                    )`  
---  
  

Parámetros:  
[\toba_datos_relacion](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_relacion.html) |  $objeto_relacion:  |   
---|---|---  
  
  
  
  
  

activar_perfil_de_datos [línea 97]
  

|  ` activar_perfil_de_datos(         )`  
---  
  

Activa el uso de perfil de datos para toda la relacion
  
  
  
  
  

activar_transaccion [línea 45]
  

|  ` activar_transaccion(         )`  
---  
  

Comando que fuerza una transacción a la hora de la sincronización
  
  
  
  
  

cargar_con_wheres [línea 142]
  

|  `boolean cargar_con_wheres(                                                      array                 $wheres                ,                                              [                 $resetear = true ]                ,                                              [                 $anexar_datos = false ]                ,                                              [                 $usar_cursores = false ]                                    )`  
---  
  

Carga las tablas de la relación especificando wheres particulares para las distintas tablas
Parámetros:  
array |  $wheres:  |   
---|---|---  
|  $resetear:  |   
|  $anexar_datos:  |   
|  $usar_cursores:  |   
  
  
  
  
  

cargar_por_clave [línea 113]
  

|  `boolean cargar_por_clave(                                                      array                 $clave                                    )`  
---  
  

Se cargan las tablas de la relación restringiendo por las claves de las tablas raiz
Parámetros:  
array |  $clave:  |   
---|---|---  
  
  
  
  
  

desactivar_transaccion [línea 54]
  

|  ` desactivar_transaccion(                                                      [                 $recursivo = false ]                                    )`  
---  
  

Fuerza a no utilizar una transacción a la hora de la sincronización.
Parámetros:  
|  $recursivo:  |   
---|---|---  
  
  
  
  
  

eliminar_todo [línea 320]
  

|  ` eliminar_todo(         )`  
---  
  

Elimina cada elemento de las tabla de la relación y luego sincroniza con la base Todo el proceso se ejecuta dentro de una transacción, si se definio así
  
  
  
  
  

esta_cargada [línea 165]
  

|  `boolean esta_cargada(         )`  
---  
  

La relacion tiene datos cargados?
  
  
  
  
  

![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) evt__post_eliminacion [línea 368]
  

|  ` evt__post_eliminacion(         )`  
---  
  

Ventana para incluír validaciones (disparar una excepcion) o disparar procesos posteriores a la eliminación La transacción con la bd ya fue iniciada (si es que hay)
  
  
  
  
  
  

![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) evt__post_sincronizacion [línea 310]
  

|  ` evt__post_sincronizacion(         )`  
---  
  

Ventana para incluír validaciones (disparar una excepcion) o disparar procesos posteriores a la sincronización La transacción con la bd aún no fue terminada (si es que hay)
  
  
  
  
  
  

![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) evt__pre_eliminacion [línea 361]
  

|  ` evt__pre_eliminacion(         )`  
---  
  

Ventana para incluír validaciones (disparar una excepcion) o disparar procesos previo a la eliminación La transacción con la bd ya fue iniciada (si es que hay)
  
  
  
  
  
  

![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) evt__pre_sincronizacion [línea 303]
  

|  ` evt__pre_sincronizacion(         )`  
---  
  

Ventana para incluír validaciones (disparar una excepcion) o disparar procesos previo a sincronizar La transacción con la bd ya fue iniciada (si es que hay)
  
  
  
  
  
  

info [línea 33]
  

|  `array info(         )`  
---  
  

Método de debug que retorna las propiedades internas
  
  
  
  
  

![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) ini [línea 27]
  

|  ` ini(         )`  
---  
  

Ventana para agregar configuraciones particulares despues de la construccion
  
  
  
  
  
  

retrasar_constraints [línea 67]
  

|  ` retrasar_constraints(         )`  
---  
  

Retraza el chequeo de constraints hasta el final de la transacción
  
  
  
  
  

set_lock_optimista [línea 87]
  

|  ` set_lock_optimista(                                                      [                 $usar = true ]                                    )`  
---  
  

Activa/Desactiva un mecanismo de chequeo de concurrencia en la edición
Parámetros:  
|  $usar:  |   
---|---|---  
  
  
  
  
  

set_usar_trim [línea 76]
  

|  ` set_usar_trim(                                                      boolean                 $usar                                    )`  
---  
  

Activa/Desactiva el uso automático del trim sobre datos en el insert o update
Parámetros:  
boolean |  $usar:  |   
---|---|---  
  
  
  
  
  

sincronizar [línea 178]
  

|  ` sincronizar(                                                      [                 $usar_cursores = false ]                ,                                              [                 $filas_tablas = null ]                                    )`  
---  
  

Sincroniza los cambios con la base de datos En caso de error se aborta la transacción (si tiene) y se lanza una excepción
Parámetros:  
|  $usar_cursores:  |   
---|---|---  
|  $filas_tablas:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba_ap_relacion_db.html)
