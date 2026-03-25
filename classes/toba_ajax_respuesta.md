# toba_ajax_respuesta

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba_ajax_respuesta.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/wiki/trac/toba/wiki/WikiStart.html "Navegar hacia la documentación WIKI") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Eis   
Eis
  * [toba_nodo_arbol](https://documentacion.siu.edu.ar/toba/api/classes/toba_nodo_arbol.html)
  * [toba_ajax_respuesta](https://documentacion.siu.edu.ar/toba/api/classes/toba_ajax_respuesta.html)
  * [toba_boton](https://documentacion.siu.edu.ar/toba/api/classes/toba_boton.html)
  * [toba_ci](https://documentacion.siu.edu.ar/toba/api/classes/toba_ci.html)
  * [toba_ci_def](https://documentacion.siu.edu.ar/toba/api/classes/toba_ci_def.html)
  * [toba_ei](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei.html)
  * [toba_ei_arbol](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_arbol.html)
  * [toba_ei_arbol_def](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_arbol_def.html)
  * [toba_ei_archivos](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_archivos.html)
  * [toba_ei_archivos_def](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_archivos_def.html)
  * [toba_ei_calendario](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_calendario.html)
  * [toba_ei_calendario_def](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_calendario_def.html)
  * [toba_ei_codigo](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_codigo.html)
  * [toba_ei_cuadro](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_cuadro.html)
  * [toba_ei_esquema](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_esquema.html)
  * [toba_ei_filtro](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_filtro.html)
  * [toba_ei_firma](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_firma.html)
  * [toba_ei_formulario](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_formulario.html)
  * [toba_ei_formulario_ml](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_formulario_ml.html)
  * [toba_ei_grafico](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_grafico.html)
  * [toba_ei_mapa](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_mapa.html)
  * [toba_ei_pantalla](https://documentacion.siu.edu.ar/toba/api/classes/toba_ei_pantalla.html)
  * [toba_evento_usuario](https://documentacion.siu.edu.ar/toba/api/classes/toba_evento_usuario.html)
  * [toba_tab](https://documentacion.siu.edu.ar/toba/api/classes/toba_tab.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_ajax_respuesta
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba_ajax_respuesta.html#sec-method-summary) |  toba_ajax_respuesta Ubicada en php/nucleo/lib/toba_ajax_respuesta.php [line 9]    
  
  
---  
Métodos Propios
|  void |  [agregar_cadena ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ajax_respuesta.html#agregar_cadena "details")()  | En caso de necesitar codificacion/decodificacion queda a cargo del consumidor  
---|---|---|---  
|  void |  [set ](https://documentacion.siu.edu.ar/toba/api/classes/toba_ajax_respuesta.html#set "details")()  | Cuando se comunica este contenido a JS se adecua el formato según como fue el pedido inicialmente (datos o html)  
  

agregar_cadena [línea 38]
  

|  ` agregar_cadena(                                                      mixed                 $clave                ,                                              mixed                 $valor                                    )`  
---  
  

Construye la respuesta gradualmente agregando pares (clave, valor), cada uno de estos valores será comunicado literalmente.
Parámetros:  
mixed |  $clave:  |   
---|---|---  
mixed |  $valor:  |   
  
  
  
  
  

set [línea 27]
  

|  ` set(                                                      mixed                 $contenido                                    )`  
---  
  

Construye la respuesta en base al contenido pasado.
Parámetros:  
mixed |  $contenido:  |   
---|---|---  
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba_ajax_respuesta.html)
