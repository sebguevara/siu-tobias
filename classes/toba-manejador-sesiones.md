# toba-manejador-sesiones

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Seguridad   
Seguridad
  * [toba_derechos](https://documentacion.siu.edu.ar/toba/api/classes/toba-derechos.html)
  * [toba_escapador](https://documentacion.siu.edu.ar/toba/api/classes/toba-escapador.html)
  * [toba_hash](https://documentacion.siu.edu.ar/toba/api/classes/toba-hash.html)
  * [toba_manejador_sesiones](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html)
  * [toba_perfil_datos](https://documentacion.siu.edu.ar/toba/api/classes/toba-perfil-datos.html)
  * [toba_perfil_funcional](https://documentacion.siu.edu.ar/toba/api/classes/toba-perfil-funcional.html)
  * [toba_usuario](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html)

autenticacion
  * [toba_autenticable](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html)
  * [toba_autenticacion](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion.html)
  * [toba_autenticacion_basica](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-basica.html)
  * [toba_autenticacion_cas](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-cas.html)
  * [toba_autenticacion_ldap](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-ldap.html)
  * [toba_autenticacion_openid](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-openid.html)
  * [toba_autenticacion_saml](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-saml.html)
  * [toba_autenticacion_saml_onelogin](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-saml-onelogin.html)

TiposUsuario
  * [toba_usuario_anonimo](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario-anonimo.html)
  * [toba_usuario_basico](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario-basico.html)
  * [toba_usuario_no_autenticado](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario-no-autenticado.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_manejador_sesiones
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#sec-method-summary) |  toba_manejador_sesiones Ubicada en php/nucleo/lib/toba_manejador_sesiones.php [line 12]    
  
  
---  
Métodos Propios
| static mixed |  [ enviar_csrf_hidden](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#mixed "details")()  |   
---|---|---|---  
| static \toba_manejador_sesiones |  [ instancia](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#\\toba_manejador_sesiones "details")()  |   
| static mixed |  [ recargar_info_instalacion](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#mixed "details")()  |   
| static mixed |  [ recargar_info_instancia](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#mixed "details")()  |   
| static mixed |  [ segmento_info_instalacion](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#mixed "details")()  |   
| static mixed |  [ verificar_directorio_toba](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#mixed "details")()  |   
|  mixed |  [__construct ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#__construct "details")()  |   
|  mixed |  [abortar_sesion_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#abortar_sesion_proyecto "details")()  | Para salir del normalmente del proyecto actual, usar 'logout()' Este metodo fuerza la eliminacion directa y esta pensado para que lo consuma el proyecto toba_editor.  
|  mixed |  [abrir_sesion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#abrir_sesion "details")()  |   
|  mixed |  [activar_editor ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#activar_editor "details")()  |   
|  mixed |  [autenticar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#autenticar "details")()  | Los fallos se registran con excepciones, en funcionamiento normal no devulve ningun valor  
|  mixed |  [borrar_segmento_editor ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#borrar_segmento_editor "details")()  |   
|  mixed |  [borrar_segmento_instalacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#borrar_segmento_instalacion "details")()  |   
|  mixed |  [borrar_segmento_instancia ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#borrar_segmento_instancia "details")()  |   
|  mixed |  [borrar_segmento_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#borrar_segmento_proyecto "details")()  |   
|  mixed |  [cambio_usuario ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#cambio_usuario "details")()  |   
|  mixed |  [cargar_clase_sesion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#cargar_clase_sesion "details")()  |   
|  mixed |  [cargar_clase_usuario ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#cargar_clase_usuario "details")()  |   
|  mixed |  [cargar_contexto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#cargar_contexto "details")()  |   
|  mixed |  [cargar_usuario ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#cargar_usuario "details")()  |   
|  mixed |  [cerrar_sesion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#cerrar_sesion "details")()  |   
|  mixed |  [comprobar_acceso_anonimo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#comprobar_acceso_anonimo "details")()  |   
|  mixed |  [control_cambio_usuario ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#control_cambio_usuario "details")()  |   
|  mixed |  [control_finalizacion_sesion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#control_finalizacion_sesion "details")()  |   
|  mixed |  [desregistrar_usuario ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#desregistrar_usuario "details")()  |   
|  mixed |  [existe_proyecto_cargado ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#existe_proyecto_cargado "details")()  |   
|  mixed |  [existe_sesion_activa ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#existe_sesion_activa "details")()  |   
|  mixed |  [existe_usuario_activo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#existe_usuario_activo "details")()  |   
|  mixed |  [finalizar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#finalizar "details")()  |   
|  mixed |  [get_autenticacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_autenticacion "details")()  |   
|  mixed |  [get_cantidad_instancias_activas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_cantidad_instancias_activas "details")()  |   
|  mixed |  [get_cantidad_instancias_cargadas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_cantidad_instancias_cargadas "details")()  |   
|  mixed |  [get_cantidad_proyectos_activos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_cantidad_proyectos_activos "details")()  |   
|  mixed |  [get_cantidad_proyectos_cargados ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_cantidad_proyectos_cargados "details")()  |   
|  array |  [get_cuentas_disponibles ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_cuentas_disponibles "details")()  |   
|  mixed |  [get_grupos_acceso ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_grupos_acceso "details")()  |   
|  mixed |  [get_id_sesion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_id_sesion "details")()  |   
|  mixed |  [get_id_usuario_instancia ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_id_usuario_instancia "details")()  |   
|  mixed |  [get_perfil_datos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_perfil_datos "details")()  |   
|  mixed |  [get_perfil_datos_activo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_perfil_datos_activo "details")()  |   
|  array |  [get_perfiles_datos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_perfiles_datos "details")()  |   
|  mixed |  [get_perfiles_funcionales ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_perfiles_funcionales "details")()  |   
|  array |  [get_perfiles_funcionales_activos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_perfiles_funcionales_activos "details")()  |   
|  mixed |  [get_proyectos_activos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_proyectos_activos "details")()  |   
|  mixed |  [get_restricciones_funcionales ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_restricciones_funcionales "details")()  |   
|  mixed |  [get_sesion_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_sesion_proyecto "details")()  |   
|  mixed |  [get_usuario_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#get_usuario_proyecto "details")()  |   
|  mixed |  [guardar_contexto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#guardar_contexto "details")()  |   
|  mixed |  [iniciar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#iniciar "details")()  |   
|  mixed |  [iniciar_sesion_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#iniciar_sesion_proyecto "details")()  |   
|  mixed |  [iniciar_session_php ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#iniciar_session_php "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  \toba_session_handler |  [instanciar_handler ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#instanciar_handler "details")()  |   
|  mixed |  [invocar_autenticar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#invocar_autenticar "details")()  |   
|  mixed |  [invocar_metodo_usuario ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#invocar_metodo_usuario "details")()  |   
|  mixed |  [login ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#login "details")()  | El parametro 3 es pasado como parametro al metodo conf__incial() de toba_sesion. Este metodo puede disparar una excepcion de tipo 'toba_error_autentificacion'  
|  mixed |  [login_anonimo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#login_anonimo "details")()  |   
|  mixed |  [logout ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#logout "details")()  |   
|  mixed |  [modo_previsualizacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#modo_previsualizacion "details")()  |   
|  mixed |  [procesar_acceso_instancia ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#procesar_acceso_instancia "details")()  |   
|  mixed |  [procesar_acceso_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#procesar_acceso_proyecto "details")()  |   
|  mixed |  [procesar_salida_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#procesar_salida_proyecto "details")()  |   
|  mixed |  [recargar_info_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#recargar_info_proyecto "details")()  |   
|  mixed |  [registar_usuario ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#registar_usuario "details")()  |   
|  mixed |  [registrar_activacion_sesion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#registrar_activacion_sesion "details")()  |   
|  mixed |  [segmento_datos_instancia ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#segmento_datos_instancia "details")()  |   
|  mixed |  [segmento_editor ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#segmento_editor "details")()  |   
|  mixed |  [segmento_info_instancia ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#segmento_info_instancia "details")()  |   
|  mixed |  [segmento_info_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#segmento_info_proyecto "details")()  |   
|  mixed |  [segmento_memoria_proyecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#segmento_memoria_proyecto "details")()  |   
|  mixed |  [segmento_memoria_puntos_control ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#segmento_memoria_puntos_control "details")()  |   
|  \toba_sesion |  [sesion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#sesion "details")()  |   
|  mixed |  [sesion_esta_extendida ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#sesion_esta_extendida "details")()  |   
|  mixed |  [sesion_posse_item_inicializacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#sesion_posse_item_inicializacion "details")()  |   
|  mixed |  [sesion_posse_metodo_inicializacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#sesion_posse_metodo_inicializacion "details")()  |   
|  mixed |  [set_autenticacion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#set_autenticacion "details")()  |   
|  mixed |  [set_perfil_datos_activo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#set_perfil_datos_activo "details")()  |   
|  mixed |  [set_perfiles_datos_activos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#set_perfiles_datos_activos "details")()  |   
|  mixed |  [set_perfiles_funcionales_activos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#set_perfiles_funcionales_activos "details")()  |   
|  \toba_usuario |  [usuario ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#usuario "details")()  |   
|  mixed |  [verificar_cambio_perfil_activo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#verificar_cambio_perfil_activo "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_enviar_csrf_hidden)
static method enviar_csrf_hidden [línea 75] 
  

|  `static mixed enviar_csrf_hidden(             )             `  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_instancia)
static method instancia [línea 28] 
  

|  `static \toba_manejador_sesiones instancia(             )             `  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_recargar_info_instalacion)
static method recargar_info_instalacion [línea 812] 
  

|  `static mixed recargar_info_instalacion(             )             `  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_recargar_info_instancia)
static method recargar_info_instancia [línea 817] 
  

|  `static mixed recargar_info_instancia(             )             `  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_segmento_info_instalacion)
static method segmento_info_instalacion [línea 1106] 
  

|  `static mixed segmento_info_instalacion(             )             `  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_verificar_directorio_toba)
static method verificar_directorio_toba [línea 36] 
  

|  `static mixed verificar_directorio_toba(             )             `  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method___construct)
__construct [línea 43]
  

|  `mixed __construct(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_abortar_sesion_proyecto)
abortar_sesion_proyecto [línea 794]
  

|  `mixed abortar_sesion_proyecto(                                                      mixed                 proyecto                ,                                              [mixed                 obs = null ]                                    )`  
---  
  

Permite controlar desde un proyecto la vida de la sesion del otro a bajo nivel.
Parámetros:  
mixed |  proyecto:  |   
---|---|---  
mixed |  obs:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_abrir_sesion)
abrir_sesion [línea 699]
  

|  `mixed abrir_sesion(                                                      [mixed                 datos_iniciales = null ]                ,                                              [mixed                 tipo = 'normal' ]                                    )`  
---  
  

Parámetros:  
mixed |  datos_iniciales:  |   
---|---|---  
mixed |  tipo:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_activar_editor)
activar_editor [línea 950]
  

|  `mixed activar_editor(         )`  
---  
  

Se encarga de inicializar a toba_editor en los proyectos ejecutados en modo previsualizacion (la inicializacion esta en la activacion de la sesion del editor y no se invocaba cuando el proyecto estaba previsualizaciondose)
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_autenticar)
autenticar [línea 965]
  

|  `mixed autenticar(                                                      mixed                 id_usuario                ,                                              [mixed                 clave = null ]                ,                                              [mixed                 datos_iniciales = null ]                                    )`  
---  
  

Lleva a cabo la autentificacion.
Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
mixed |  clave:  |   
mixed |  datos_iniciales:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_borrar_segmento_editor)
borrar_segmento_editor [línea 1190]
  

|  `mixed borrar_segmento_editor(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_borrar_segmento_instalacion)
borrar_segmento_instalacion [línea 1174]
  

|  `mixed borrar_segmento_instalacion(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_borrar_segmento_instancia)
borrar_segmento_instancia [línea 1182]
  

|  `mixed borrar_segmento_instancia(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_borrar_segmento_proyecto)
borrar_segmento_proyecto [línea 1197]
  

|  `mixed borrar_segmento_proyecto(                                                      [mixed                 proyecto = null ]                                    )`  
---  
  

Parámetros:  
mixed |  proyecto:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_cambio_usuario)
cambio_usuario [línea 163]
  

|  `mixed cambio_usuario(                                                      string                 actual                ,                                              string                 nuevo                ,                                              [mixed                 datos_iniciales = null ]                                    )`  
---  
  

Realiza un cambio de usuario en runtime
Parámetros:  
string |  actual:  |   
---|---|---  
string |  nuevo:  |   
mixed |  datos_iniciales:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_cargar_clase_sesion)
cargar_clase_sesion [línea 858]
  

|  `mixed cargar_clase_sesion(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_cargar_clase_usuario)
cargar_clase_usuario [línea 868]
  

|  `mixed cargar_clase_usuario(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_cargar_contexto)
cargar_contexto [línea 837]
  

|  `mixed cargar_contexto(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_cargar_usuario)
cargar_usuario [línea 679]
  

|  `mixed cargar_usuario(                                                      [mixed                 id_usuario = null ]                                    )`  
---  
  

Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_cerrar_sesion)
cerrar_sesion [línea 771]
  

|  `mixed cerrar_sesion(                                                      [mixed                 observaciones = null ]                                    )`  
---  
  

Parámetros:  
mixed |  observaciones:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_comprobar_acceso_anonimo)
comprobar_acceso_anonimo [línea 579]
  

|  `mixed comprobar_acceso_anonimo(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_control_cambio_usuario)
control_cambio_usuario [línea 720]
  

|  `mixed control_cambio_usuario(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_control_finalizacion_sesion)
control_finalizacion_sesion [línea 732]
  

|  `mixed control_finalizacion_sesion(         )`  
---  
  

Controla el cierre de la sesion.
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_desregistrar_usuario)
desregistrar_usuario [línea 781]
  

|  `mixed desregistrar_usuario(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_existe_proyecto_cargado)
existe_proyecto_cargado [línea 338]
  

|  `mixed existe_proyecto_cargado(                                                      mixed                 proyecto                                    )`  
---  
  

Responde si un proyecto puntual fue cargado
Parámetros:  
mixed |  proyecto:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_existe_sesion_activa)
existe_sesion_activa [línea 245]
  

|  `mixed existe_sesion_activa(                                                      [mixed                 proyecto = null ]                                    )`  
---  
  

Devuelve true si existe una sesion para el proyecto actual
Parámetros:  
mixed |  proyecto:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_existe_usuario_activo)
existe_usuario_activo [línea 236]
  

|  `mixed existe_usuario_activo(                                                      [mixed                 instancia = null ]                                    )`  
---  
  

Devuelve true si existe un usuario logueado en la instancia
Parámetros:  
mixed |  instancia:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_finalizar)
finalizar [línea 598]
  

|  `mixed finalizar(         )`  
---  
  

El nucleo finaliza el manejador. Se persiste el usuario y la sesion
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_autenticacion)
get_autenticacion [línea 203]
  

|  `mixed get_autenticacion(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_cantidad_instancias_activas)
get_cantidad_instancias_activas [línea 283]
  

|  `mixed get_cantidad_instancias_activas(         )`  
---  
  

Devuelve la cantidad de instancias que poseen un usuario activo
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_cantidad_instancias_cargadas)
get_cantidad_instancias_cargadas [línea 275]
  

|  `mixed get_cantidad_instancias_cargadas(         )`  
---  
  

Devuelve la cantidad de instancias cargadas (con o sin usuarios activos)
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_cantidad_proyectos_activos)
get_cantidad_proyectos_activos [línea 305]
  

|  `mixed get_cantidad_proyectos_activos(         )`  
---  
  

Devuelve la cantidad de proyectos que poseen una sesion abierta
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_cantidad_proyectos_cargados)
get_cantidad_proyectos_cargados [línea 297]
  

|  `mixed get_cantidad_proyectos_cargados(         )`  
---  
  

Devuelve la cantidad de proyectos cargadas (con o sin sesiones)
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_cuentas_disponibles)
get_cuentas_disponibles [línea 1038]
  

|  `array get_cuentas_disponibles(         )`  
---  
  

Devuelve un arreglo conteniendo las cuentas alternativas del usuario (si es que existen) Incluye ademas el usuario actual bajo el indice 'usuario_actual'
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_grupos_acceso)
get_grupos_acceso [línea 398]
  

|  `mixed get_grupos_acceso(         )`  
---  
  

  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_id_sesion)
get_id_sesion [línea 254]
  

|  `mixed get_id_sesion(                                                      [mixed                 proyecto = null ]                                    )`  
---  
  

Devuelve el ID de la sesion actual. Este es el ID utilizado por toba para registrar la sesion en la base.
Parámetros:  
mixed |  proyecto:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_id_usuario_instancia)
get_id_usuario_instancia [línea 265]
  

|  `mixed get_id_usuario_instancia(         )`  
---  
  

Devuelve el ID del usuario logueado a la instancia actual.
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_perfil_datos)
get_perfil_datos [línea 424]
  

|  `mixed get_perfil_datos(         )`  
---  
  

Determina el perfil de datos del usuario actual
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_perfil_datos_activo)
get_perfil_datos_activo [línea 446]
  

|  `mixed get_perfil_datos_activo(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_perfiles_datos)
get_perfiles_datos [línea 437]
  

|  `array get_perfiles_datos(         )`  
---  
  

Determina los perfiles de datos del usuario actual
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_perfiles_funcionales)
get_perfiles_funcionales [línea 346]
  

|  `mixed get_perfiles_funcionales(         )`  
---  
  

Determina los perfiles funcionales pertenecientes del usuario actual
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_perfiles_funcionales_activos)
get_perfiles_funcionales_activos [línea 368]
  

|  `array get_perfiles_funcionales_activos(         )`  
---  
  

Retorna los perfiles funcionales activos en la sesión actual
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_proyectos_activos)
get_proyectos_activos [línea 320]
  

|  `mixed get_proyectos_activos(         )`  
---  
  

Devuelve la cantidad de proyectos que poseen una sesion abierta
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_restricciones_funcionales)
get_restricciones_funcionales [línea 359]
  

|  `mixed get_restricciones_funcionales(         )`  
---  
  

Determina los ids de restricciones funcionales pertenecientes al usuario actual segun sus perfiles activos
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_sesion_proyecto)
get_sesion_proyecto [línea 905]
  

|  `mixed get_sesion_proyecto(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_get_usuario_proyecto)
get_usuario_proyecto [línea 878]
  

|  `mixed get_usuario_proyecto(                                                      mixed                 id_usuario                                    )`  
---  
  

Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_guardar_contexto)
guardar_contexto [línea 825]
  

|  `mixed guardar_contexto(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_iniciar)
iniciar [línea 529]
  

|  `mixed iniciar(         )`  
---  
  

El nucleo inicializa el manejador.
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_iniciar_sesion_proyecto)
iniciar_sesion_proyecto [línea 182]
  

|  `mixed iniciar_sesion_proyecto(                                                      mixed                 datos_iniciales                                    )`  
---  
  

Entrada a un proyecto desde la operación de inicializacion de sesion
Parámetros:  
mixed |  datos_iniciales:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_iniciar_session_php)
iniciar_session_php [línea 59]
  

|  `mixed iniciar_session_php(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_instanciar_handler)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) instanciar_handler [línea 1211]
  

|  `\toba_session_handler instanciar_handler(         )`  
---  
  

Devuelve una instancia del configudor de session
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_invocar_autenticar)
invocar_autenticar [línea 889]
  

|  `mixed invocar_autenticar(                                                      mixed                 id_usuario                ,                                              mixed                 clave                ,                                              mixed                 datos_iniciales                                    )`  
---  
  

Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
mixed |  clave:  |   
mixed |  datos_iniciales:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_invocar_metodo_usuario)
invocar_metodo_usuario [línea 893]
  

|  `mixed invocar_metodo_usuario(                                                      mixed                 metodo                ,                                              mixed                 parametros                                    )`  
---  
  

Parámetros:  
mixed |  metodo:  |   
---|---|---  
mixed |  parametros:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_login)
login [línea 93]
  

|  `mixed login(                                                      mixed                 id_usuario                ,                                              [mixed                 clave = null ]                ,                                              [mixed                 datos_iniciales = null ]                                    )`  
---  
  

Logueo a una instancia.
Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
mixed |  clave:  |   
mixed |  datos_iniciales:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_login_anonimo)
login_anonimo [línea 118]
  

|  `mixed login_anonimo(                                                      [mixed                 datos_iniciales = null ]                                    )`  
---  
  

Acceso de un usuario aninimo a la instancia.
Parámetros:  
mixed |  datos_iniciales:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_logout)
logout [línea 139]
  

|  `mixed logout(                                                      [mixed                 observaciones = null ]                                    )`  
---  
  

Salida de la sesion creada desde un proyecto
Parámetros:  
mixed |  observaciones:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_modo_previsualizacion)
modo_previsualizacion [línea 939]
  

|  `mixed modo_previsualizacion(         )`  
---  
  

Indica si el proyecto esta ejecutandose en modo previsualizacion
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_procesar_acceso_instancia)
procesar_acceso_instancia [línea 611]
  

|  `mixed procesar_acceso_instancia(                                                      [mixed                 id_usuario = null ]                ,                                              [mixed                 datos_iniciales = null ]                                    )`  
---  
  

Se crea el usuario y la sesion en la instancia
Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
mixed |  datos_iniciales:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_procesar_acceso_proyecto)
procesar_acceso_proyecto [línea 630]
  

|  `mixed procesar_acceso_proyecto(                                                      [mixed                 datos_iniciales = null ]                                    )`  
---  
  

Se accede a un proyecto directamente
Parámetros:  
mixed |  datos_iniciales:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_procesar_salida_proyecto)
procesar_salida_proyecto [línea 654]
  

|  `mixed procesar_salida_proyecto(                                                      [mixed                 observaciones = null ]                                    )`  
---  
  

Salida de un proyecto. Dispara en cascada la salida de la instancia y la instalacion si es necesario.
Parámetros:  
mixed |  observaciones:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_recargar_info_proyecto)
recargar_info_proyecto [línea 803]
  

|  `mixed recargar_info_proyecto(                                                      mixed                 proyecto                                    )`  
---  
  

Parámetros:  
mixed |  proyecto:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_registar_usuario)
registar_usuario [línea 693]
  

|  `mixed registar_usuario(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_registrar_activacion_sesion)
registrar_activacion_sesion [línea 713]
  

|  `mixed registrar_activacion_sesion(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_segmento_datos_instancia)
segmento_datos_instancia [línea 1124]
  

|  `mixed segmento_datos_instancia(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_segmento_editor)
segmento_editor [línea 1133]
  

|  `mixed segmento_editor(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_segmento_info_instancia)
segmento_info_instancia [línea 1115]
  

|  `mixed segmento_info_instancia(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_segmento_info_proyecto)
segmento_info_proyecto [línea 1142]
  

|  `mixed segmento_info_proyecto(                                                      [mixed                 proyecto = null ]                                    )`  
---  
  

Parámetros:  
mixed |  proyecto:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_segmento_memoria_proyecto)
segmento_memoria_proyecto [línea 1154]
  

|  `mixed segmento_memoria_proyecto(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_segmento_memoria_puntos_control)
segmento_memoria_puntos_control [línea 1163]
  

|  `mixed segmento_memoria_puntos_control(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_sesion)
sesion [línea 508]
  

|  `\toba_sesion sesion(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_sesion_esta_extendida)
sesion_esta_extendida [línea 916]
  

|  `mixed sesion_esta_extendida(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_sesion_posse_item_inicializacion)
sesion_posse_item_inicializacion [línea 922]
  

|  `mixed sesion_posse_item_inicializacion(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_sesion_posse_metodo_inicializacion)
sesion_posse_metodo_inicializacion [línea 927]
  

|  `mixed sesion_posse_metodo_inicializacion(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_set_autenticacion)
set_autenticacion [línea 198]
  

|  `mixed set_autenticacion(                                                      \toba_autenticable                 autenticacion                                    )`  
---  
  

Delega la autenticación del proyecto a un objeto
Parámetros:  
\toba_autenticable |  autenticacion:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_set_perfil_datos_activo)
set_perfil_datos_activo [línea 458]
  

|  `mixed set_perfil_datos_activo(                                                      mixed                 id_perfil                                    )`  
---  
  

Parámetros:  
mixed |  id_perfil:  |   
---|---|---  
  
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_set_perfiles_datos_activos)
set_perfiles_datos_activos [línea 472]
  

|  `mixed set_perfiles_datos_activos(                                                      array                 perfiles                                    )`  
---  
  

Fija cuales son los perfiles de datos activos para el usuario actual, chequea contra configurados en base
Parámetros:  
array |  perfiles:  |   
---|---|---  
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_set_perfiles_funcionales_activos)
set_perfiles_funcionales_activos [línea 377]
  

|  `mixed set_perfiles_funcionales_activos(                                                      array                 activos                                    )`  
---  
  

Activa un subconjunto de los perfiles funcionales propios del usuario actual
Parámetros:  
array |  activos:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_usuario)
usuario [línea 489]
  

|  `\toba_usuario usuario(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html#method_verificar_cambio_perfil_activo)
verificar_cambio_perfil_activo [línea 404]
  

|  `mixed verificar_cambio_perfil_activo(         )`  
---  
  

  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-manejador-sesiones.html)
  *[toba_derechos]: \toba_derechos
  *[toba_escapador]: \toba_escapador
  *[toba_hash]: \toba_hash
  *[toba_manejador_sesiones]: \toba_manejador_sesiones
  *[toba_perfil_datos]: \toba_perfil_datos
  *[toba_perfil_funcional]: \toba_perfil_funcional
  *[toba_usuario]: \toba_usuario
  *[toba_autenticable]: \toba_autenticable
  *[toba_autenticacion]: \toba_autenticacion
  *[toba_autenticacion_basica]: \toba_autenticacion_basica
  *[toba_autenticacion_cas]: \toba_autenticacion_cas
  *[toba_autenticacion_ldap]: \toba_autenticacion_ldap
  *[toba_autenticacion_openid]: \toba_autenticacion_openid
  *[toba_autenticacion_saml]: \toba_autenticacion_saml
  *[toba_autenticacion_saml_onelogin]: \toba_autenticacion_saml_onelogin
  *[toba_usuario_anonimo]: \toba_usuario_anonimo
  *[toba_usuario_basico]: \toba_usuario_basico
  *[toba_usuario_no_autenticado]: \toba_usuario_no_autenticado
