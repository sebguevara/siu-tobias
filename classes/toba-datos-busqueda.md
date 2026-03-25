# toba-datos-busqueda

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html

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
# toba_datos_busqueda
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#sec-method-summary) |  toba_datos_busqueda Ubicada en php/nucleo/componentes/persistencia/toba_datos_busqueda.php [line 8]    
  
  
---  
Métodos Propios
|  array |  [buscar_filas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#buscar_filas "details")()  |   
---|---|---|---  
|  array |  [buscar_ids ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#buscar_ids "details")()  |   
|  array |  [get_columnas_orden ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#get_columnas_orden "details")()  |   
|  bool |  [hay_ordenamiento ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#hay_ordenamiento "details")()  |   
|  mixed |  [limpiar_condiciones ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#limpiar_condiciones "details")()  |   
|  mixed |  [set_columnas_orden ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#set_columnas_orden "details")()  |   
|  mixed |  [set_condicion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#set_condicion "details")()  |   
|  mixed |  [set_padre ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#set_padre "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#method_buscar_filas)
buscar_filas [línea 77]
  

|  `array buscar_filas(         )`  
---  
  

Dado los criterios seteados, retorna las filas de los registros de la tabla
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#method_buscar_ids)
buscar_ids [línea 60]
  

|  `array buscar_ids(         )`  
---  
  

Dado los criterios seteados busca los ids de los registros de la tabla
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#method_get_columnas_orden)
get_columnas_orden [línea 103]
  

|  `array get_columnas_orden(         )`  
---  
  

Retorna un arreglo con las columnas definidas para el ordenamiento
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#method_hay_ordenamiento)
hay_ordenamiento [línea 94]
  

|  `bool hay_ordenamiento(         )`  
---  
  

Verifica si existe ordenamiento de los datos o no
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#method_limpiar_condiciones)
limpiar_condiciones [línea 51]
  

|  `mixed limpiar_condiciones(         )`  
---  
  

Limpia las condiciones
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#method_set_columnas_orden)
set_columnas_orden [línea 113]
  

|  `mixed set_columnas_orden(                                                      [array                 cols = array() ]                                    )`  
---  
  

Fija que columnas se utilizaran para realizar el ordenamiento de los datos, el orden posicional en el arreglo define que columna se utiliza antes.
Parámetros:  
array |  cols:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#method_set_condicion)
set_condicion [línea 43]
  

|  `mixed set_condicion(                                                      string                 campo                ,                                              string                 operador                ,                                              mixed                 valor                                    )`  
---  
  

Fuerza que en la búsqueda se respete una condición sobre los registros de la tabla
Parámetros:  
string |  campo:  |   
---|---|---  
string |  operador:  |   
mixed |  valor:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html#method_set_padre)
set_padre [línea 32]
  

|  `mixed set_padre(                                                      string                 tabla_padre                ,                                              string                 id_padre                                    )`  
---  
  

Fuerza que en la búsqueda se tome en cuenta solo los registros hijos de un padre
Parámetros:  
string |  tabla_padre:  |   
---|---|---  
string |  id_padre:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-busqueda.html)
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
