# toba-ajax-respuesta

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-ajax-respuesta.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Eis   
Eis
  * [toba_nodo_arbol](https://documentacion.siu.edu.ar/toba/api/classes/toba-nodo-arbol.html)
  * [toba_ajax_respuesta](https://documentacion.siu.edu.ar/toba/api/classes/toba-ajax-respuesta.html)
  * [toba_boton](https://documentacion.siu.edu.ar/toba/api/classes/toba-boton.html)
  * [toba_ci](https://documentacion.siu.edu.ar/toba/api/classes/toba-ci.html)
  * [toba_ei](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei.html)
  * [toba_ei_arbol](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-arbol.html)
  * [toba_ei_archivos](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-archivos.html)
  * [toba_ei_calendario](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-calendario.html)
  * [toba_ei_codigo](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-codigo.html)
  * [toba_ei_esquema](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-esquema.html)
  * [toba_ei_filtro](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-filtro.html)
  * [toba_ei_formulario](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-formulario.html)
  * [toba_ei_formulario_ml](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-formulario-ml.html)
  * [toba_ei_grafico](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-grafico.html)
  * [toba_ei_pantalla](https://documentacion.siu.edu.ar/toba/api/classes/toba-ei-pantalla.html)
  * [toba_evento_usuario](https://documentacion.siu.edu.ar/toba/api/classes/toba-evento-usuario.html)
  * [toba_tab](https://documentacion.siu.edu.ar/toba/api/classes/toba-tab.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_ajax_respuesta
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-ajax-respuesta.html#sec-method-summary) |  toba_ajax_respuesta Ubicada en php/nucleo/lib/toba_ajax_respuesta.php [line 9]    
  
  
---  
Métodos Propios
|  mixed |  [agregar_cadena ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ajax-respuesta.html#agregar_cadena "details")()  | En caso de necesitar codificacion/decodificacion queda a cargo del consumidor  
---|---|---|---  
|  mixed |  [set ](https://documentacion.siu.edu.ar/toba/api/classes/toba-ajax-respuesta.html#set "details")()  | Cuando se comunica este contenido a JS se adecua el formato según como fue el pedido inicialmente (datos o html)  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ajax-respuesta.html#method_agregar_cadena)
agregar_cadena [línea 38]
  

|  `mixed agregar_cadena(                                                      mixed                 clave                ,                                              mixed                 valor                                    )`  
---  
  

Construye la respuesta gradualmente agregando pares (clave, valor), cada uno de estos valores será comunicado literalmente.
Parámetros:  
mixed |  clave:  |   
---|---|---  
mixed |  valor:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-ajax-respuesta.html#method_set)
set [línea 27]
  

|  `mixed set(                                                      mixed                 contenido                                    )`  
---  
  

Construye la respuesta en base al contenido pasado.
Parámetros:  
mixed |  contenido:  |   
---|---|---  
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-ajax-respuesta.html)
  *[toba_nodo_arbol]: \toba_nodo_arbol
  *[toba_ajax_respuesta]: \toba_ajax_respuesta
  *[toba_boton]: \toba_boton
  *[toba_ci]: \toba_ci
  *[toba_ei]: \toba_ei
  *[toba_ei_arbol]: \toba_ei_arbol
  *[toba_ei_archivos]: \toba_ei_archivos
  *[toba_ei_calendario]: \toba_ei_calendario
  *[toba_ei_codigo]: \toba_ei_codigo
  *[toba_ei_esquema]: \toba_ei_esquema
  *[toba_ei_filtro]: \toba_ei_filtro
  *[toba_ei_formulario]: \toba_ei_formulario
  *[toba_ei_formulario_ml]: \toba_ei_formulario_ml
  *[toba_ei_grafico]: \toba_ei_grafico
  *[toba_ei_pantalla]: \toba_ei_pantalla
  *[toba_evento_usuario]: \toba_evento_usuario
  *[toba_tab]: \toba_tab
