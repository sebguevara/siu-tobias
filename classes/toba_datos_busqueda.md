# toba_datos_busqueda

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html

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
# toba_datos_busqueda
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html#sec-method-summary) |  toba_datos_busqueda Ubicada en php/nucleo/componentes/persistencia/toba_datos_busqueda.php [line 8]    
  
  
---  
Métodos Propios
|  array |  [buscar_filas ](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html#buscar_filas "details")()  |   
---|---|---|---  
|  array |  [buscar_ids ](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html#buscar_ids "details")()  |   
|  array |  [get_columnas_orden ](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html#get_columnas_orden "details")()  |   
|  boolean |  [hay_ordenamiento ](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html#hay_ordenamiento "details")()  |   
|  void |  [limpiar_condiciones ](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html#limpiar_condiciones "details")()  |   
|  void |  [set_columnas_orden ](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html#set_columnas_orden "details")()  |   
|  void |  [set_condicion ](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html#set_condicion "details")()  |   
|  void |  [set_padre ](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html#set_padre "details")()  |   
  

buscar_filas [línea 77]
  

|  `array buscar_filas(         )`  
---  
  

Dado los criterios seteados, retorna las filas de los registros de la tabla
  
  
  
  
  

buscar_ids [línea 60]
  

|  `array buscar_ids(         )`  
---  
  

Dado los criterios seteados busca los ids de los registros de la tabla
  
  
  
  
  

get_columnas_orden [línea 103]
  

|  `array get_columnas_orden(         )`  
---  
  

Retorna un arreglo con las columnas definidas para el ordenamiento
  
  
  
  
  

hay_ordenamiento [línea 94]
  

|  `boolean hay_ordenamiento(         )`  
---  
  

Verifica si existe ordenamiento de los datos o no
  
  
  
  
  

limpiar_condiciones [línea 51]
  

|  ` limpiar_condiciones(         )`  
---  
  

Limpia las condiciones
  
  
  
  
  

set_columnas_orden [línea 113]
  

|  ` set_columnas_orden(                                                      [array                 $cols = array() ]                                    )`  
---  
  

Fija que columnas se utilizaran para realizar el ordenamiento de los datos, el orden posicional en el arreglo define que columna se utiliza antes.
Parámetros:  
array |  $cols:  |   
---|---|---  
  
  
  
  
  

set_condicion [línea 43]
  

|  ` set_condicion(                                                      string                 $campo                ,                                              string                 $operador                ,                                              mixed                 $valor                                    )`  
---  
  

Fuerza que en la búsqueda se respete una condición sobre los registros de la tabla
Parámetros:  
string |  $campo:  |   
---|---|---  
string |  $operador:  |   
mixed |  $valor:  |   
  
  
  
  
  

set_padre [línea 32]
  

|  ` set_padre(                                                      string                 $tabla_padre                ,                                              string                 $id_padre                                    )`  
---  
  

Fuerza que en la búsqueda se tome en cuenta solo los registros hijos de un padre
Parámetros:  
string |  $tabla_padre:  |   
---|---|---  
string |  $id_padre:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba_datos_busqueda.html)
