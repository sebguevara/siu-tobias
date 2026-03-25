# toba-datos-relacion

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html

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
# toba_datos_relacion
Resúmen de la Clase | [Métodos Heredados](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#sec-inherited) | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#sec-method-summary) |  [toba_componente](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html)  
| toba_datos_relacion Ubicada en php/nucleo/componentes/persistencia/toba_datos_relacion.php [line 9]    
  
  
---  
Métodos Heredados
Heredado de **toba_componente**
> 

[toba_componente::__construct()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method___construct) 

> 

[toba_componente::__sleep()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method___sleep) 

> 

[toba_componente::set_modo_compatible_manejo_sesion()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_set_modo_compatible_manejo_sesion) 

> 

[toba_componente::ini()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_ini) 

> 

[toba_componente::destruir()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_destruir) 

> 

[toba_componente::log()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_log) 

> 

[toba_componente::get_nombre()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_get_nombre) 

> 

[toba_componente::get_titulo()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_get_titulo) 

> 

[toba_componente::get_id()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_get_id) 

> 

[toba_componente::inicializado()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_inicializado) 

> 

[toba_componente::get_parametro()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_get_parametro) 

> 

[toba_componente::controlador()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_controlador) 

> 

[toba_componente::invocar_callback()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_invocar_callback) 

> 

[toba_componente::get_mensaje()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_get_mensaje) 

> 

[toba_componente::informar_msg()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_informar_msg) 

> 

[toba_componente::informar()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_informar) 

> 

[toba_componente::borrar_memoria()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_borrar_memoria) 

> 

[toba_componente::mantener_estado_sesion()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_mantener_estado_sesion) 

> 

[toba_componente::set_propiedades_sesion()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_set_propiedades_sesion) 

> 

[toba_componente::eliminar_estado_sesion()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_eliminar_estado_sesion) 

> 

[toba_componente::get_estado_sesion()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_get_estado_sesion) 

> 

[toba_componente::set_controlador()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_set_controlador) 

> 

[toba_componente::dependencia()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_dependencia) 

> 

[toba_componente::dep()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_dep) 

> 

[toba_componente::agregar_dependencia()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_agregar_dependencia) 

> 

[toba_componente::agregar_dependencia_por_indice()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_agregar_dependencia_por_indice) 

> 

[toba_componente::dependencia_cargada()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_dependencia_cargada) 

> 

[toba_componente::existe_dependencia()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_existe_dependencia) 

> 

[toba_componente::get_dependencias()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_get_dependencias) 

> 

[toba_componente::get_cantidad_dependencias()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_get_cantidad_dependencias) 

> 

[toba_componente::get_dependencias_clase()](https://documentacion.siu.edu.ar/toba/api/classes/toba-componente.html#method_get_dependencias_clase) 
  
---  
  

Métodos Propios
| static \Structures_Graph |  [ grafo_relaciones](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#\\Structures_Graph "details")()  |   
---|---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  mixed |  [armar_xml ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#armar_xml "details")()  | d) Para cada registro de cada tabla hija, agrega un nodo al nodo creado en c) y llama recursivamente a la función  
|  bool |  [cargar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#cargar "details")()  |   
|  mixed |  [crear_relaciones ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#crear_relaciones "details")()  |   
|  mixed |  [crear_tablas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#crear_tablas "details")()  |   
|  mixed |  [desactivar_tablas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#desactivar_tablas "details")()  |   
|  mixed |  [disparar_validacion_tablas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#disparar_validacion_tablas "details")()  |   
|  mixed |  [dump_contenido ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#dump_contenido "details")()  |   
|  mixed |  [dump_esquema ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#dump_esquema "details")()  |   
|  mixed |  [eliminar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#eliminar "details")()  |   
|  mixed |  [eliminar_todo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#eliminar_todo "details")()  |   
|  bool |  [esta_cargada ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#esta_cargada "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  mixed |  [evt__validar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#evt__validar "details")()  |   
|  bool |  [existe_tabla ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#existe_tabla "details")()  |   
|  mixed |  [forzar_insercion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#forzar_insercion "details")()  | Se utiliza para forzar una clonación completa de los datos una relación.  
|  mixed |  [get_columnas_tabla_hija ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_columnas_tabla_hija "details")()  |   
|  mixed |  [get_columnas_tabla_padre ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_columnas_tabla_padre "details")()  |   
|  array |  [get_conjunto_datos_interno ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_conjunto_datos_interno "details")()  |   
|  string |  [get_fuente ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_fuente "details")()  |   
|  array |  [get_lista_tablas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_lista_tablas "details")()  |   
|  mixed |  [get_persistidor ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_persistidor "details")()  |   
|  array |  [get_relaciones_activas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_relaciones_activas "details")()  |   
|  array |  [get_tablas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_tablas "details")()  |   
|  array |  [get_tablas_activas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_tablas_activas "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  mixed |  [get_tablas_hijas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_tablas_hijas "details")()  |   
|  array |  [get_tablas_raiz ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_tablas_raiz "details")()  |   
|  mixed |  [get_xml ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#get_xml "details")()  |   
|  bool |  [hay_cambios ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#hay_cambios "details")()  |   
|  mixed |  [ini ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#ini "details")()  |   
|  array |  [orden_carga ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#orden_carga "details")()  |   
|  array |  [orden_sincronizacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#orden_sincronizacion "details")()  |   
|  \toba_ap_relacion_db |  [persistidor ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#persistidor "details")()  |   
|  mixed |  [resetear ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#resetear "details")()  |   
|  mixed |  [resetear_cursores ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#resetear_cursores "details")()  |   
|  mixed |  [set_cargado ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#set_cargado "details")()  |   
|  mixed |  [sincronizar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#sincronizar "details")()  |   
|  mixed |  [sincronizar_filas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#sincronizar_filas "details")()  |   
|  \toba_datos_tabla |  [tabla ](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#tabla "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_grafo_relaciones)
static method grafo_relaciones [línea 308] 
  

|  `static \Structures_Graph grafo_relaciones(                                                                       mixed                     tablas                     ,                                                           mixed                     relaciones                                                 )             `  
---  
  

Retorna un grafo representando un conjunto de tablas y sus relaciones
Parámetros:  
mixed |  tablas:  |   
---|---|---  
mixed |  relaciones:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_armar_xml)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) armar_xml [línea 718]
  

|  `mixed armar_xml(                                                      \SimpleXMLElement                 xml                ,                                              string                 tabla                ,                                              mixed                 clave                                    )`  
---  
  

Arma un nodo XML para un registro de un datos tabla, con sus columnas como atributos y sus registros de tablas hijas como nuevos nodos internos Es un método recursivo con la siguiente estructura: a) Setea el cursor en el registro dado de la tabla dada b) agrega los datos del registro en el que se está parado como atributos del nodo xml recibido c) Para cada tabla hija agrega un nodo al nodo dado.
Parámetros:  
\SimpleXMLElement |  xml:  |   
---|---|---  
string |  tabla:  |   
mixed |  clave:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_cargar)
cargar [línea 512]
  

|  `bool cargar(                                                      [array                 clave = array() ]                                    )`  
---  
  

Utiliza la carga por clave del administrador de persistencia Carga la tabla raiz de la relación y a partir de allí ramifica la carga a sus relaciones
Parámetros:  
array |  clave:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_crear_relaciones)
crear_relaciones [línea 97]
  

|  `mixed crear_relaciones(         )`  
---  
  

Para cada relación definida crea una toba_relacion_entre_tablas Determina cual es la tabla raiz
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_crear_tablas)
crear_tablas [línea 79]
  

|  `mixed crear_tablas(         )`  
---  
  

Carga los datos_tabla y les pone los topes mínimos y máximos
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_desactivar_tablas)
desactivar_tablas [línea 137]
  

|  `mixed desactivar_tablas(                                                      mixed                 tablas                                    )`  
---  
  

Deshabilita la tabla o las tablas recibidas para la carga y la sincronización
Parámetros:  
mixed |  tablas:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_disparar_validacion_tablas)
disparar_validacion_tablas [línea 447]
  

|  `mixed disparar_validacion_tablas(         )`  
---  
  

Valida cada una de las tablas incluídas en la relación
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_dump_contenido)
dump_contenido [línea 153]
  

|  `mixed dump_contenido(                                                      [mixed                 etiqueta = null ]                                    )`  
---  
  

Muestra un dump de los datos y los cambios realizados a los mismos desde la carga
Parámetros:  
mixed |  etiqueta:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_dump_esquema)
dump_esquema [línea 167]
  

|  `mixed dump_esquema(                                                      [mixed                 titulo = null ]                                    )`  
---  
  

Muestra un esquema de las tablas y los mapeos de las filas SOLO USAR PARA DEBUG! envia todos los datos al cliente en forma plana!
Parámetros:  
mixed |  titulo:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_eliminar)
eliminar [línea 623]
  

|  `mixed eliminar(         )`  
---  
  

Usar eliminar_todo, es más explícito
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_eliminar_todo)
eliminar_todo [línea 612]
  

|  `mixed eliminar_todo(         )`  
---  
  

Elimina y sincroniza en el medio de persistencia todos los datos cargados en la relación
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_esta_cargada)
esta_cargada [línea 531]
  

|  `bool esta_cargada(         )`  
---  
  

La relacion ha sido cargada con datos?
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_evt__validar)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) evt__validar [línea 442]
  

|  `mixed evt__validar(         )`  
---  
  

Ventana para validaciones específicas, se ejecuta justo antes de la sincronización
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_existe_tabla)
existe_tabla [línea 411]
  

|  `bool existe_tabla(                                                      string                 tabla                                    )`  
---  
  

Determina si una tabla es parte de la relación
Parámetros:  
string |  tabla:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_forzar_insercion)
forzar_insercion [línea 550]
  

|  `mixed forzar_insercion(         )`  
---  
  

Fuerza a que los datos_tabla contenidos marquen todos sus filas como nuevas Esto implica que a la hora de la sincronización se van a generar INSERTS para todas las filas.
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_columnas_tabla_hija)
get_columnas_tabla_hija [línea 673]
  

|  `mixed get_columnas_tabla_hija(                                                      mixed                 datos                                    )`  
---  
  

Parámetros:  
mixed |  datos:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_columnas_tabla_padre)
get_columnas_tabla_padre [línea 662]
  

|  `mixed get_columnas_tabla_padre(                                                      mixed                 datos                                    )`  
---  
  

Parámetros:  
mixed |  datos:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_conjunto_datos_interno)
get_conjunto_datos_interno [línea 458]
  

|  `array get_conjunto_datos_interno(         )`  
---  
  

Retorna la estructura de datos utilizada por las tablas para mantener registro del estado de sus datos
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_fuente)
get_fuente [línea 642]
  

|  `string get_fuente(         )`  
---  
  

Fuente de datos que utiliza el objeto y sus dependencias
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_lista_tablas)
get_lista_tablas [línea 340]
  

|  `array get_lista_tablas(         )`  
---  
  

Retorna los identificadores de los datos_tabla incluídos en la relación
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_persistidor)
get_persistidor [línea 501]
  

|  `mixed get_persistidor(         )`  
---  
  

  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_relaciones_activas)
get_relaciones_activas [línea 391]
  

|  `array get_relaciones_activas(         )`  
---  
  

Retorna relaciones de las tablas que están habilitadas para la carga y la sincronización
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_tablas)
get_tablas [línea 363]
  

|  `array get_tablas(         )`  
---  
  

Retorna las tablas de una relación
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_tablas_activas)
get_tablas_activas [línea 372]
  

|  `array get_tablas_activas(         )`  
---  
  

Retorna las tablas que están habilitadas para la carga y la sincronización
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_tablas_hijas)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) get_tablas_hijas [línea 747]
  

|  `mixed get_tablas_hijas(                                                      string                 tabla                                    )`  
---  
  

Dada una tabla del DR, recupera los identificadores de las tablas hijas
Parámetros:  
string |  tabla:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_tablas_raiz)
get_tablas_raiz [línea 633]
  

|  `array get_tablas_raiz(         )`  
---  
  

Retorna el id de las tablas que no tienen padres en la relación
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_get_xml)
get_xml [línea 689]
  

|  `mixed get_xml(                                                      \SimpleXMLElement                 xml                                    )`  
---  
  

Carga en el nodo xml los datos cargados en el DR. Funciona sólo para relaciones que se modelan como un árbol, no grafos.
Parámetros:  
\SimpleXMLElement |  xml:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_hay_cambios)
hay_cambios [línea 651]
  

|  `bool hay_cambios(         )`  
---  
  

Determina si los datos cargados difieren de los datos existentes en el medio de persistencia
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_ini)
ini [línea 55]
  

|  `mixed ini(         )`  
---  
  

Ventana para agregar configuraciones particulares al inicio de la vida completa del componente
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_orden_carga)
orden_carga [línea 299]
  

|  `array orden_carga(         )`  
---  
  

Retorna el orden hacia adelante en el cual se deben cargar las tablas Por defecto es el mismo que el orden de sincronización
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_orden_sincronizacion)
orden_sincronizacion [línea 263]
  

|  `array orden_sincronizacion(         )`  
---  
  

Retorna el orden hacia adelante en el cual se deben sincronizar las tablas El orden predeterminado es el orden topologico de las tablas
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_persistidor)
persistidor [línea 474]
  

|  `\toba_ap_relacion_db persistidor(         )`  
---  
  

Retorna una referenca al Adm.Persistencia de la relación
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_resetear)
resetear [línea 420]
  

|  `mixed resetear(         )`  
---  
  

Retorna al estado inicial todas las tablas incluídas Para volver a utilizar estas tablas se debe cargar nuevamente la relación con datos
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_resetear_cursores)
resetear_cursores [línea 431]
  

|  `mixed resetear_cursores(         )`  
---  
  

Asegura que ningún cursor de alguna tabla se encuentre posicionado en ninguna fila específica
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_set_cargado)
set_cargado [línea 540]
  

|  `mixed set_cargado(                                                      bool                 cargado                                    )`  
---  
  

Notifica a la relacion que sus tablas han sido o no cargadas
Parámetros:  
bool |  cargado:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_sincronizar)
sincronizar [línea 560]
  

|  `mixed sincronizar(                                                      [mixed                 usar_cursores = false ]                                    )`  
---  
  

Sincroniza los cambios con el medio de persistencia
Parámetros:  
mixed |  usar_cursores:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_sincronizar_filas)
sincronizar_filas [línea 592]
  

|  `mixed sincronizar_filas(                                                      mixed                 filas_tablas                                    )`  
---  
  

Sincroniza los cambios con el medio de persistencia
Parámetros:  
mixed |  filas_tablas:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html#method_tabla)
tabla [línea 350]
  

|  `\toba_datos_tabla tabla(                                                      string                 tabla                                    )`  
---  
  

Retorna una referencia a una tabla perteneciente a la relación
Parámetros:  
string |  tabla:  |   
---|---|---  
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-datos-relacion.html)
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
  *[toba_componente]: \toba_componente
  *[toba_componente::__construct()]: \toba_componente::__construct()
  *[toba_componente::__sleep()]: \toba_componente::__sleep()
  *[toba_componente::set_modo_compatible_manejo_sesion()]: \toba_componente::set_modo_compatible_manejo_sesion()
  *[toba_componente::ini()]: \toba_componente::ini()
  *[toba_componente::destruir()]: \toba_componente::destruir()
  *[toba_componente::log()]: \toba_componente::log()
  *[toba_componente::get_nombre()]: \toba_componente::get_nombre()
  *[toba_componente::get_titulo()]: \toba_componente::get_titulo()
  *[toba_componente::get_id()]: \toba_componente::get_id()
  *[toba_componente::inicializado()]: \toba_componente::inicializado()
  *[toba_componente::get_parametro()]: \toba_componente::get_parametro()
  *[toba_componente::controlador()]: \toba_componente::controlador()
  *[toba_componente::invocar_callback()]: \toba_componente::invocar_callback()
  *[toba_componente::get_mensaje()]: \toba_componente::get_mensaje()
  *[toba_componente::informar_msg()]: \toba_componente::informar_msg()
  *[toba_componente::informar()]: \toba_componente::informar()
  *[toba_componente::borrar_memoria()]: \toba_componente::borrar_memoria()
  *[toba_componente::mantener_estado_sesion()]: \toba_componente::mantener_estado_sesion()
  *[toba_componente::set_propiedades_sesion()]: \toba_componente::set_propiedades_sesion()
  *[toba_componente::eliminar_estado_sesion()]: \toba_componente::eliminar_estado_sesion()
  *[toba_componente::get_estado_sesion()]: \toba_componente::get_estado_sesion()
  *[toba_componente::set_controlador()]: \toba_componente::set_controlador()
  *[toba_componente::dependencia()]: \toba_componente::dependencia()
  *[toba_componente::dep()]: \toba_componente::dep()
  *[toba_componente::agregar_dependencia()]: \toba_componente::agregar_dependencia()
  *[toba_componente::agregar_dependencia_por_indice()]: \toba_componente::agregar_dependencia_por_indice()
  *[toba_componente::dependencia_cargada()]: \toba_componente::dependencia_cargada()
  *[toba_componente::existe_dependencia()]: \toba_componente::existe_dependencia()
  *[toba_componente::get_dependencias()]: \toba_componente::get_dependencias()
  *[toba_componente::get_cantidad_dependencias()]: \toba_componente::get_cantidad_dependencias()
  *[toba_componente::get_dependencias_clase()]: \toba_componente::get_dependencias_clase()
