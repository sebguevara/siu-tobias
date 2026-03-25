# toba-usuario

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html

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
# toba_usuario
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#sec-method-summary) |  Implementa interfaces: 
  * toba_interface_usuario

toba_usuario Ubicada en php/nucleo/lib/toba_usuario.php [line 9]    
  
  
---  
Métodos Propios
| static bool |  [ autenticar](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#bool "details")()  |   
---|---|---|---  
| static mixed |  [ bloquear_ip](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static mixed |  [ bloquear_usuario](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static mixed |  [ es_ip_rechazada](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static bool |  [ es_usuario_bloqueado](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#bool "details")()  |   
| static mixed |  [ existe_usuario](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static mixed |  [ forzar_cambio_clave](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static mixed |  [ generar_clave_aleatoria](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static int |  [ get_cantidad_intentos_en_ventana_temporal](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#int "details")()  |   
| static int |  [ get_cantidad_intentos_usuario_en_ventana_temporal](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#int "details")()  |   
| static mixed |  [ reemplazar_clave_vencida](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static mixed |  [ registrar_error_login](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static mixed |  [ set_clave_usuario](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static mixed |  [ verificar_clave_no_utilizada](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static mixed |  [ verificar_clave_vencida](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
| static bool |  [ verificar_composicion_clave](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#bool "details")()  |   
| static mixed |  [ verificar_periodo_minimo_cambio](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#mixed "details")()  |   
|  mixed |  [__construct ](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#__construct "details")()  |   
|  string |  [get_id ](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#get_id "details")()  |   
|  mixed |  [get_id_en_arai ](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#get_id_en_arai "details")()  |   
|  string |  [get_nombre ](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#get_nombre "details")()  |   
|  string |  [get_perfil_datos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#get_perfil_datos "details")()  |   
|  mixed |  [get_perfiles_datos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#get_perfiles_datos "details")()  |   
|  array |  [get_perfiles_funcionales ](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#get_perfiles_funcionales "details")()  |   
|  mixed |  [get_restricciones_funcionales ](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#get_restricciones_funcionales "details")()  |   
|  mixed |  [set_clave ](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#set_clave "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_autenticar)
static method autenticar [línea 15] 
  

|  `static bool autenticar(                                                                       mixed                     id_usuario                     ,                                                           mixed                     clave                     ,                                                           mixed                     datos_inciales  = null ]                                                )             `  
---  
  

Determina si la clave de un usuario es válida Se invoca al iniciar el proceso de login a la instancia
Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
mixed |  clave:  |   
mixed |  datos_inciales:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_bloquear_ip)
static method bloquear_ip [línea 49] 
  

|  `static mixed bloquear_ip(                                                                       mixed                     ip                                                 )             `  
---  
  

El núcleo en base al parámetro de configuración de cantidad de intentos, pide bloquear una IP
Parámetros:  
mixed |  ip:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_bloquear_usuario)
static method bloquear_usuario [línea 52] 
  

|  `static mixed bloquear_usuario(                                                                       mixed                     usuario                                                 )             `  
---  
  

El núcleo, en base a las configuraciones del proyecto, pide bloquear un usuario
Parámetros:  
mixed |  usuario:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_es_ip_rechazada)
static method es_ip_rechazada [línea 47] 
  

|  `static mixed es_ip_rechazada(                                                                       mixed                     ip                                                 )             `  
---  
  

Determina si una IP dada esta bloqueada por el sistema
Parámetros:  
mixed |  ip:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_es_usuario_bloqueado)
static method es_usuario_bloqueado [línea 53] 
  

|  `static bool es_usuario_bloqueado(                                                                       mixed                     usuario                                                 )             `  
---  
  

Determina si un usuario dado fue bloqueado
Parámetros:  
mixed |  usuario:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_existe_usuario)
static method existe_usuario [línea 206] 
  

|  `static mixed existe_usuario(                                                                       mixed                     id_usuario                                                 )             `  
---  
  

Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_forzar_cambio_clave)
static method forzar_cambio_clave [línea 129] 
  

|  `static mixed forzar_cambio_clave(                                                                       mixed                     usuario                                                 )             `  
---  
  

Parámetros:  
mixed |  usuario:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_generar_clave_aleatoria)
static method generar_clave_aleatoria [línea 72] 
  

|  `static mixed generar_clave_aleatoria(                                                                       mixed                     long                                                 )             `  
---  
  

Parámetros:  
mixed |  long:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_get_cantidad_intentos_en_ventana_temporal)
static method get_cantidad_intentos_en_ventana_temporal [línea 50] 
  

|  `static int get_cantidad_intentos_en_ventana_temporal(                                                                       mixed                     ip                     ,                                                           mixed                     ventana_temporal  = null ]                                                )             `  
---  
  

Retorna la cantidad de intentos fallidos desde una IP en una ventana de tiempo
Parámetros:  
mixed |  ip:  |   
---|---|---  
mixed |  ventana_temporal:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_get_cantidad_intentos_usuario_en_ventana_temporal)
static method get_cantidad_intentos_usuario_en_ventana_temporal [línea 51] 
  

|  `static int get_cantidad_intentos_usuario_en_ventana_temporal(                                                                       mixed                     usuario                     ,                                                           mixed                     ventana_temporal  = null ]                                                )             `  
---  
  

Retorna la cantidad de intentos fallidos de un usuario en una ventana de tiempo
Parámetros:  
mixed |  usuario:  |   
---|---|---  
mixed |  ventana_temporal:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_reemplazar_clave_vencida)
static method reemplazar_clave_vencida [línea 108] 
  

|  `static mixed reemplazar_clave_vencida(                                                                       mixed                     clave_plana                     ,                                                           mixed                     usuario                     ,                                                           mixed                     dias_validez  = null ]                    ,                                                           mixed                     con_transaccion  = true ]                                                )             `  
---  
  

Parámetros:  
mixed |  clave_plana:  |   
---|---|---  
mixed |  usuario:  |   
mixed |  dias_validez:  |   
mixed |  con_transaccion:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_registrar_error_login)
static method registrar_error_login [línea 48] 
  

|  `static mixed registrar_error_login(                                                                       mixed                     usuario                     ,                                                           mixed                     ip                     ,                                                           mixed                     texto                                                 )             `  
---  
  

El núcleo informa que un usuario ingreso credenciales incorrectas
Parámetros:  
mixed |  usuario:  |   
---|---|---  
mixed |  ip:  |   
mixed |  texto:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_set_clave_usuario)
static method set_clave_usuario [línea 94] 
  

|  `static mixed set_clave_usuario(                                                                       mixed                     clave_plana                     ,                                                           mixed                     usuario                                                 )             `  
---  
  

Parámetros:  
mixed |  clave_plana:  |   
---|---|---  
mixed |  usuario:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_verificar_clave_no_utilizada)
static method verificar_clave_no_utilizada [línea 141] 
  

|  `static mixed verificar_clave_no_utilizada(                                                                       mixed                     clave_plana                     ,                                                           mixed                     usuario                     ,                                                           mixed                     no_repetidas  = null ]                                                )             `  
---  
  

Parámetros:  
mixed |  clave_plana:  |   
---|---|---  
mixed |  usuario:  |   
mixed |  no_repetidas:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_verificar_clave_vencida)
static method verificar_clave_vencida [línea 156] 
  

|  `static mixed verificar_clave_vencida(                                                                       mixed                     id_usuario                                                 )             `  
---  
  

Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_verificar_composicion_clave)
static method verificar_composicion_clave [línea 180] 
  

|  `static bool verificar_composicion_clave(                                                                       string                     pwd                     ,                                                           int                     largo_minimo  = null ]                                                )             `  
---  
  

Verifica la composicion y largo de una contraseña de usuario, lanza excepcion cuando falla la validacion, de lo contrario retorna true.
Parámetros:  
string |  pwd:  |   
---|---|---  
int |  largo_minimo:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_verificar_periodo_minimo_cambio)
static method verificar_periodo_minimo_cambio [línea 166] 
  

|  `static mixed verificar_periodo_minimo_cambio(                                                                       mixed                     usuario                     ,                                                           mixed                     periodo                                                 )             `  
---  
  

Parámetros:  
mixed |  usuario:  |   
---|---|---  
mixed |  periodo:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method___construct)
__construct [línea 11]
  

|  `mixed __construct(                                                      mixed                 id_usuario                                    )`  
---  
  

Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_get_id)
get_id [línea 20]
  

|  `string get_id(         )`  
---  
  

ID del usuario
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_get_id_en_arai)
get_id_en_arai [línea 25]
  

|  `mixed get_id_en_arai(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_get_nombre)
get_nombre [línea 30]
  

|  `string get_nombre(         )`  
---  
  

Nombre del usuario
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_get_perfil_datos)
get_perfil_datos [línea 66]
  

|  `string get_perfil_datos(         )`  
---  
  

  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_get_perfiles_datos)
get_perfiles_datos [línea 40]
  

|  `mixed get_perfiles_datos(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_get_perfiles_funcionales)
get_perfiles_funcionales [línea 35]
  

|  `array get_perfiles_funcionales(         )`  
---  
  

  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_get_restricciones_funcionales)
get_restricciones_funcionales [línea 57]
  

|  `mixed get_restricciones_funcionales(                                                      [mixed                 perfiles = null ]                                    )`  
---  
  

return array Restricciones funcionales a las que pertenece el usuario, opcionalmente filtrando por determinados perfiles
Parámetros:  
mixed |  perfiles:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html#method_set_clave)
set_clave [línea 89]
  

|  `mixed set_clave(                                                      mixed                 clave_plana                                    )`  
---  
  

Parámetros:  
mixed |  clave_plana:  |   
---|---|---  
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-usuario.html)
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
