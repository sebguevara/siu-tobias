# toba-xml-tablas

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Varios   
Varios
  * [toba_abm](https://documentacion.siu.edu.ar/toba/api/classes/toba-abm.html)
  * [toba_clase_datos](https://documentacion.siu.edu.ar/toba/api/classes/toba-clase-datos.html)
  * [toba_clase_php](https://documentacion.siu.edu.ar/toba/api/classes/toba-clase-php.html)
  * [toba_editor_archivos](https://documentacion.siu.edu.ar/toba/api/classes/toba-editor-archivos.html)
  * [toba_editor_texto](https://documentacion.siu.edu.ar/toba/api/classes/toba-editor-texto.html)
  * [toba_encriptador](https://documentacion.siu.edu.ar/toba/api/classes/toba-encriptador.html)
  * [toba_extractor_clases](https://documentacion.siu.edu.ar/toba/api/classes/toba-extractor-clases.html)
  * [toba_ini](https://documentacion.siu.edu.ar/toba/api/classes/toba-ini.html)
  * [toba_manejador_archivos](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-archivos.html)
  * [toba_manejador_procesos](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-procesos.html)
  * [toba_manejador_tabs](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-tabs.html)
  * [toba_nodo_basico](https://documentacion.siu.edu.ar/toba/api/classes/toba-nodo-basico.html)
  * [toba_parser_ayuda](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-ayuda.html)
  * [toba_sincronizador_archivos](https://documentacion.siu.edu.ar/toba/api/classes/toba-sincronizador-archivos.html)
  * [toba_svn](https://documentacion.siu.edu.ar/toba/api/classes/toba-svn.html)
  * [toba_texto](https://documentacion.siu.edu.ar/toba/api/classes/toba-texto.html)
  * [toba_xml](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml.html)
  * [toba_xml_tablas](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_xml_tablas
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#sec-method-summary) |  toba_xml_tablas Ubicada en php/lib/toba_xml_tablas.php [line 7]    
  
  
---  
Métodos Propios
| static mixed |  [ decode](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#mixed "details")()  |   
---|---|---|---  
| static mixed |  [ encode](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#mixed "details")()  |   
|  mixed |  [__construct ](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#__construct "details")()  |   
|  mixed |  [get_tablas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#get_tablas "details")()  | $tablas = array( 'tabla' => array( 0 => array('campo' => 'valor', ..)  
|  \DOMDocument |  [get_xml ](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#get_xml "details")()  |   
|  mixed |  [guardar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#guardar "details")()  |   
|  mixed |  [insertar_db ](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#insertar_db "details")()  |   
|  mixed |  [set_tablas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#set_tablas "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#method_decode)
static method decode [línea 160] 
  

|  `static mixed decode(                                                                       mixed                     valor                                                 )             `  
---  
  

Decodifica un valor desde UTF-8
Parámetros:  
mixed |  valor:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#method_encode)
static method encode [línea 148] 
  

|  `static mixed encode(                                                                       mixed                     valor                                                 )             `  
---  
  

Codifica un valor a UTF-8
Parámetros:  
mixed |  valor:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#method___construct)
__construct [línea 16]
  

|  `mixed __construct(                                                      [mixed                 archivo = null ]                                    )`  
---  
  

Parámetros:  
mixed |  archivo:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#method_get_tablas)
get_tablas [línea 63]
  

|  `mixed get_tablas(         )`  
---  
  

Retorna un arreglo asociativo por nombre de tabla conteniendo dentro un recordset
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#method_get_xml)
get_xml [línea 138]
  

|  `\DOMDocument get_xml(         )`  
---  
  

Devuelve el xml generado hasta el momento
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#method_guardar)
guardar [línea 129]
  

|  `mixed guardar(                                                      string                 archivo                                    )`  
---  
  

Inicia el guardado del xml en el archivo especificado
Parámetros:  
string |  archivo:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#method_insertar_db)
insertar_db [línea 91]
  

|  `mixed insertar_db(                                                      mixed                 conexion                ,                                              [mixed                 path_proyecto = null ]                                    )`  
---  
  

Dada la información contenida en el xml intenta insertar los datos en una base En caso de falla, se sigue adelante en la transacción utilizando SAVEPOINTs (postgres>=8.0)
Parámetros:  
mixed |  conexion:  |   
---|---|---  
mixed |  path_proyecto:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html#method_set_tablas)
set_tablas [línea 32]
  

|  `mixed set_tablas(                                                      mixed                 arreglo                ,                                              [mixed                 nombre = 'tablas' ]                ,                                              [mixed                 nodo_raiz = null ]                                    )`  
---  
  

Carga el xml con un nodo por cada tabla, uno por cada registro y dentro uno por cada propiedad <tablas> <$tabla> <fila> <$campo>$valor</$campo>
Parámetros:  
mixed |  arreglo:  |   
---|---|---  
mixed |  nombre:  |   
mixed |  nodo_raiz:  |   
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-xml-tablas.html)
  *[toba_abm]: \toba_abm
  *[toba_clase_datos]: \toba_clase_datos
  *[toba_clase_php]: \toba_clase_php
  *[toba_editor_archivos]: \toba_editor_archivos
  *[toba_editor_texto]: \toba_editor_texto
  *[toba_encriptador]: \toba_encriptador
  *[toba_extractor_clases]: \toba_extractor_clases
  *[toba_ini]: \toba_ini
  *[toba_manejador_archivos]: \toba_manejador_archivos
  *[toba_manejador_procesos]: \toba_manejador_procesos
  *[toba_manejador_tabs]: \toba_manejador_tabs
  *[toba_nodo_basico]: \toba_nodo_basico
  *[toba_parser_ayuda]: \toba_parser_ayuda
  *[toba_sincronizador_archivos]: \toba_sincronizador_archivos
  *[toba_svn]: \toba_svn
  *[toba_texto]: \toba_texto
  *[toba_xml]: \toba_xml
  *[toba_xml_tablas]: \toba_xml_tablas
