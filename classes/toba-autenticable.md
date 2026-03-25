# toba-autenticable

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
autenticacion   
autenticacion
  * [toba_autenticable](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html)
  * [toba_autenticacion](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion.html)
  * [toba_autenticacion_basica](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-basica.html)
  * [toba_autenticacion_cas](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-cas.html)
  * [toba_autenticacion_ldap](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-ldap.html)
  * [toba_autenticacion_openid](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-openid.html)
  * [toba_autenticacion_saml](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-saml.html)
  * [toba_autenticacion_saml_onelogin](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticacion-saml-onelogin.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_autenticable
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html#sec-method-summary) |  Array  
| toba_autenticable Ubicada en php/nucleo/lib/toba_autenticable.php [line 6]    
  
  
---  
Métodos Propios
|  bool |  [autenticar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html#autenticar "details")()  |   
---|---|---|---  
|  mixed |  [verificar_clave_vencida ](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html#verificar_clave_vencida "details")()  |   
|  mixed |  [verificar_logout ](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html#verificar_logout "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html#method_autenticar)
autenticar [línea 14]
  

|  `bool autenticar(                                                                       id_usuario                ,                                                               clave                ,                                              [                 datos_iniciales = null ]                                    )`  
---  
  

Parámetros:  
|  id_usuario:  |   
---|---|---  
|  clave:  |   
|  datos_iniciales:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html#method_verificar_clave_vencida)
verificar_clave_vencida [línea 16]
  

|  `mixed verificar_clave_vencida(                                                      mixed                 id_usuario                                    )`  
---  
  

Parámetros:  
mixed |  id_usuario:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html#method_verificar_logout)
verificar_logout [línea 21]
  

|  `mixed verificar_logout(         )`  
---  
  

Verifica en cada pedido de pagina que el usuario actual siga logueado (si aplica al metodo de autenticacion)
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-autenticable.html)
  *[toba_autenticable]: \toba_autenticable
  *[toba_autenticacion]: \toba_autenticacion
  *[toba_autenticacion_basica]: \toba_autenticacion_basica
  *[toba_autenticacion_cas]: \toba_autenticacion_cas
  *[toba_autenticacion_ldap]: \toba_autenticacion_ldap
  *[toba_autenticacion_openid]: \toba_autenticacion_openid
  *[toba_autenticacion_saml]: \toba_autenticacion_saml
  *[toba_autenticacion_saml_onelogin]: \toba_autenticacion_saml_onelogin
