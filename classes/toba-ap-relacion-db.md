# toba-ap-relacion-db

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html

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
# toba_ap_relacion_db
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#sec-method-summary) |  Implementa interfaces: 
  * toba_ap_relacion

toba_ap_relacion_db Ubicada en php/nucleo/componentes/persistencia/toba_ap_relacion_db.php [line 6]    
  
  
---  
Métodos Propios
|  mixed |  [__construct ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#__construct "details")()  |   
---|---|---|---  
|  mixed |  [activar_perfil_de_datos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#activar_perfil_de_datos "details")()  |   
|  mixed |  [activar_transaccion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#activar_transaccion "details")()  |   
|  bool |  [cargar_con_wheres ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#cargar_con_wheres "details")()  |   
|  bool |  [cargar_por_clave ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#cargar_por_clave "details")()  |   
|  mixed |  [desactivar_transaccion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#desactivar_transaccion "details")()  | Generalmente por que la transaccion la abre/cierra algun proceso de nivel superior  
|  mixed |  [eliminar_todo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#eliminar_todo "details")()  |   
|  bool |  [esta_cargada ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#esta_cargada "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  mixed |  [evt__post_eliminacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#evt__post_eliminacion "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  mixed |  [evt__post_sincronizacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#evt__post_sincronizacion "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  mixed |  [evt__pre_eliminacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#evt__pre_eliminacion "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  mixed |  [evt__pre_sincronizacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#evt__pre_sincronizacion "details")()  |   
|  array |  [info ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#info "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  mixed |  [ini ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#ini "details")()  |   
|  mixed |  [retrasar_constraints ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#retrasar_constraints "details")()  |   
|  mixed |  [set_lock_optimista ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#set_lock_optimista "details")()  |   
|  mixed |  [set_usar_trim ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#set_usar_trim "details")()  |   
|  mixed |  [sincronizar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#sincronizar "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method___construct)
__construct [línea 15]
  

|  `mixed __construct(                                                      \toba_datos_relacion                 objeto_relacion                                    )`  
---  
  

Parámetros:  
\toba_datos_relacion |  objeto_relacion:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_activar_perfil_de_datos)
activar_perfil_de_datos [línea 97]
  

|  `mixed activar_perfil_de_datos(         )`  
---  
  

Activa el uso de perfil de datos para toda la relacion
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_activar_transaccion)
activar_transaccion [línea 45]
  

|  `mixed activar_transaccion(         )`  
---  
  

Comando que fuerza una transacción a la hora de la sincronización
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_cargar_con_wheres)
cargar_con_wheres [línea 142]
  

|  `bool cargar_con_wheres(                                                      array                 wheres                ,                                              [mixed                 resetear = true ]                ,                                              [mixed                 anexar_datos = false ]                ,                                              [mixed                 usar_cursores = false ]                                    )`  
---  
  

Carga las tablas de la relación especificando wheres particulares para las distintas tablas
Parámetros:  
array |  wheres:  |   
---|---|---  
mixed |  resetear:  |   
mixed |  anexar_datos:  |   
mixed |  usar_cursores:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_cargar_por_clave)
cargar_por_clave [línea 113]
  

|  `bool cargar_por_clave(                                                      array                 clave                                    )`  
---  
  

Se cargan las tablas de la relación restringiendo por las claves de las tablas raiz
Parámetros:  
array |  clave:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_desactivar_transaccion)
desactivar_transaccion [línea 54]
  

|  `mixed desactivar_transaccion(                                                      [mixed                 recursivo = false ]                                    )`  
---  
  

Fuerza a no utilizar una transacción a la hora de la sincronización.
Parámetros:  
mixed |  recursivo:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_eliminar_todo)
eliminar_todo [línea 320]
  

|  `mixed eliminar_todo(         )`  
---  
  

Elimina cada elemento de las tabla de la relación y luego sincroniza con la base Todo el proceso se ejecuta dentro de una transacción, si se definio así
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_esta_cargada)
esta_cargada [línea 165]
  

|  `bool esta_cargada(         )`  
---  
  

La relacion tiene datos cargados?
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_evt__post_eliminacion)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) evt__post_eliminacion [línea 368]
  

|  `mixed evt__post_eliminacion(         )`  
---  
  

Ventana para incluír validaciones (disparar una excepcion) o disparar procesos posteriores a la eliminación La transacción con la bd ya fue iniciada (si es que hay)
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_evt__post_sincronizacion)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) evt__post_sincronizacion [línea 310]
  

|  `mixed evt__post_sincronizacion(         )`  
---  
  

Ventana para incluír validaciones (disparar una excepcion) o disparar procesos posteriores a la sincronización La transacción con la bd aún no fue terminada (si es que hay)
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_evt__pre_eliminacion)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) evt__pre_eliminacion [línea 361]
  

|  `mixed evt__pre_eliminacion(         )`  
---  
  

Ventana para incluír validaciones (disparar una excepcion) o disparar procesos previo a la eliminación La transacción con la bd ya fue iniciada (si es que hay)
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_evt__pre_sincronizacion)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) evt__pre_sincronizacion [línea 303]
  

|  `mixed evt__pre_sincronizacion(         )`  
---  
  

Ventana para incluír validaciones (disparar una excepcion) o disparar procesos previo a sincronizar La transacción con la bd ya fue iniciada (si es que hay)
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_info)
info [línea 33]
  

|  `array info(         )`  
---  
  

Método de debug que retorna las propiedades internas
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_ini)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) ini [línea 27]
  

|  `mixed ini(         )`  
---  
  

Ventana para agregar configuraciones particulares despues de la construccion
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_retrasar_constraints)
retrasar_constraints [línea 67]
  

|  `mixed retrasar_constraints(         )`  
---  
  

Retraza el chequeo de constraints hasta el final de la transacción
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_set_lock_optimista)
set_lock_optimista [línea 87]
  

|  `mixed set_lock_optimista(                                                      [mixed                 usar = true ]                                    )`  
---  
  

Activa/Desactiva un mecanismo de chequeo de concurrencia en la edición
Parámetros:  
mixed |  usar:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_set_usar_trim)
set_usar_trim [línea 76]
  

|  `mixed set_usar_trim(                                                      bool                 usar                                    )`  
---  
  

Activa/Desactiva el uso automático del trim sobre datos en el insert o update
Parámetros:  
bool |  usar:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html#method_sincronizar)
sincronizar [línea 178]
  

|  `mixed sincronizar(                                                      [mixed                 usar_cursores = false ]                ,                                              [mixed                 filas_tablas = null ]                                    )`  
---  
  

Sincroniza los cambios con la base de datos En caso de error se aborta la transacción (si tiene) y se lanza una excepción
Parámetros:  
mixed |  usar_cursores:  |   
---|---|---  
mixed |  filas_tablas:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-ap-relacion-db.html)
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
