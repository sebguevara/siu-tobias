# toba-db

**Source:** https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html

---

![](https://documentacion.siu.edu.ar/toba/api/img/logo.png) |  [Centrales](https://documentacion.siu.edu.ar/toba/api/packages/Centrales.html) | [Componentes](https://documentacion.siu.edu.ar/toba/api/packages/Componentes.html) | [consola](https://documentacion.siu.edu.ar/toba/api/packages/consola.html) | [Debug](https://documentacion.siu.edu.ar/toba/api/packages/Debug.html) | [Default](https://documentacion.siu.edu.ar/toba/api/packages/Default.html) | [Fuentes](https://documentacion.siu.edu.ar/toba/api/packages/Fuentes.html) | [SalidaGrafica](https://documentacion.siu.edu.ar/toba/api/packages/SalidaGrafica.html) | [Seguridad](https://documentacion.siu.edu.ar/toba/api/packages/Seguridad.html) | [SIUToba](https://documentacion.siu.edu.ar/toba/api/packages/SIUToba.html) | [Varios](https://documentacion.siu.edu.ar/toba/api/packages/Varios.html) | [Deprecated](https://documentacion.siu.edu.ar/toba/api/deprecated.html) |  [ ![](https://documentacion.siu.edu.ar/toba/api/img/wiki-small.png) ](https://documentacion.siu.edu.ar/toba/docs/intro "Navegar hacia la documentación") ![](https://documentacion.siu.edu.ar/toba/api/img/php.png) [ ![](https://documentacion.siu.edu.ar/toba/api/img/javascript-small.png) ](https://documentacion.siu.edu.ar/toba/api_js/index.html "Navegar hacia la documentación JAVASCRIPT")  
---|---|---  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
![](https://documentacion.siu.edu.ar/toba/api/img/empty.png)  
Fuentes   
Fuentes
  * [toba_admin_fuentes](https://documentacion.siu.edu.ar/toba/api/classes/toba-admin-fuentes.html)
  * [toba_auditoria_tablas_postgres](https://documentacion.siu.edu.ar/toba/api/classes/toba-auditoria-tablas-postgres.html)
  * [toba_db](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html)
  * [toba_fuente_datos](https://documentacion.siu.edu.ar/toba/api/classes/toba-fuente-datos.html)
  * [toba_info_relacion_entre_tablas](https://documentacion.siu.edu.ar/toba/api/classes/toba-info-relacion-entre-tablas.html)
  * [toba_mensajes](https://documentacion.siu.edu.ar/toba/api/classes/toba-mensajes.html)

Drivers
  * [toba_db_informix](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-informix.html)
  * [toba_db_mysql](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-mysql.html)
  * [toba_db_odbc](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-odbc.html)
  * [toba_db_postgres7](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-postgres7.html)
  * [toba_db_sqlserver](https://documentacion.siu.edu.ar/toba/api/classes/toba-db-sqlserver.html)

ParsersErrores
  * [toba_parser_error_db](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db.html)
  * [toba_parser_error_db_postgres7](https://documentacion.siu.edu.ar/toba/api/classes/toba-parser-error-db-postgres7.html)

[[ Top ]](javascript:scroll\(0,0\)) | 
# toba_db
Resúmen de la Clase | [Métodos Propios](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sec-method-summary) |  toba_db Ubicada en php/lib/db/toba_db.php [line 16]    
  
  
---  
Métodos Propios
|  mixed |  [__construct ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#__construct "details")()  |   
---|---|---|---  
|  mixed |  [abortar_transaccion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#abortar_transaccion "details")()  |   
|  mixed |  [abrir_transaccion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#abrir_transaccion "details")()  |   
|  mixed |  [activar_registro_consulta ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#activar_registro_consulta "details")()  |   
|  mixed |  [activar_registro_ejecucion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#activar_registro_ejecucion "details")()  |   
|  mixed |  [cerrar_transaccion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#cerrar_transaccion "details")()  |   
|  mixed |  [conectar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#conectar "details")()  |   
|  array |  [consultar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#consultar "details")()  |   
|  array |  [consultar_fila ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#consultar_fila "details")()  | Es útil cuando se sabe de antemano que el resultado es una única fila  
|  mixed |  [crear_lenguaje_procedural ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#crear_lenguaje_procedural "details")()  | redefinido en los hijos  
|  mixed |  [destruir ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#destruir "details")()  |   
|  string |  [dsn_parameters_implode ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#dsn_parameters_implode "details")()  |   
|  mixed |  [ejecutar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#ejecutar "details")()  |   
|  mixed |  [ejecutar_archivo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#ejecutar_archivo "details")()  |   
|  mixed |  [ejecutar_transaccion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#ejecutar_transaccion "details")()  |   
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) |  mixed |  [es_campo_candidato_descripcion ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#es_campo_candidato_descripcion "details")()  |   
|  mixed |  [exportar_registro ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#exportar_registro "details")()  |   
|  mixed |  [get_definicion_columnas ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_definicion_columnas "details")()  |   
|  string |  [get_dsn ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_dsn "details")()  |   
|  mixed |  [get_error_toba ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_error_toba "details")()  |   
|  array |  [get_info_debug ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_info_debug "details")()  |   
|  object |  [get_manejador_auditoria ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_manejador_auditoria "details")()  |   
|  array |  [get_opciones_sql_campo_externo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_opciones_sql_campo_externo "details")()  |   
|  array |  [get_parametros ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_parametros "details")()  |   
|  \PDO |  [get_pdo ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_pdo "details")()  |   
|  mixed |  [get_semantica_valor_defecto ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_semantica_valor_defecto "details")()  |   
|  mixed |  [get_separador_comentarios ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_separador_comentarios "details")()  |   
|  mixed |  [get_sql_carga_descripciones ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_sql_carga_descripciones "details")()  |   
|  mixed |  [get_sql_carga_tabla ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_sql_carga_tabla "details")()  |   
|  mixed |  [get_tipo_datos_generico ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#get_tipo_datos_generico "details")()  |   
|  bool |  [hay_datos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#hay_datos "details")()  |   
|  mixed |  [quote ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#quote "details")()  |   
|  string |  [recuperar_secuencia ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#recuperar_secuencia "details")()  |   
|  mixed |  [reset_info_debug ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#reset_info_debug "details")()  |   
|  mixed |  [retrasar_constraints ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#retrasar_constraints "details")()  |   
|  mixed |  [retrazar_constraints ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#retrazar_constraints "details")()  |   
|  mixed |  [sentencia ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sentencia "details")()  |   
|  mixed |  [sentencia_agregar_binarios ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sentencia_agregar_binarios "details")()  |   
|  int |  [sentencia_cantidad_afectados ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sentencia_cantidad_afectados "details")()  |   
|  array |  [sentencia_consultar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sentencia_consultar "details")()  |   
|  array |  [sentencia_consultar_fila ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sentencia_consultar_fila "details")()  |   
|  array |  [sentencia_datos ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sentencia_datos "details")()  |   
|  int |  [sentencia_ejecutar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sentencia_ejecutar "details")()  |   
|  mixed |  [sentencia_eliminar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sentencia_eliminar "details")()  | Se usa para liberar el resource de un blob y poder seguir operando con el archivo.  
|  int |  [sentencia_preparar ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#sentencia_preparar "details")()  |   
|  mixed |  [set_logger ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#set_logger "details")()  |   
|  mixed |  [set_modo_debug ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#set_modo_debug "details")()  |   
|  mixed |  [set_parser_errores ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#set_parser_errores "details")()  |   
|  mixed |  [ultimo_insert_id ](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#ultimo_insert_id "details")()  |   
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method___construct)
__construct [línea 64]
  

|  `mixed __construct(                                                      mixed                 profile                ,                                              mixed                 usuario                ,                                              mixed                 clave                ,                                              mixed                 base                ,                                              [mixed                 puerto = null ]                ,                                              [mixed                 server = '' ]                ,                                              [mixed                 sslmode = '' ]                ,                                              [mixed                 cert_path = '' ]                ,                                              [mixed                 key_path = '' ]                ,                                              [mixed                 crl_path = '' ]                ,                                              [mixed                 cacert_path = '' ]                                    )`  
---  
  

Constructor de la clase
Parámetros:  
mixed |  profile:  |   
---|---|---  
mixed |  usuario:  |   
mixed |  clave:  |   
mixed |  base:  |   
mixed |  puerto:  |   
mixed |  server:  |   
mixed |  sslmode:  |   
mixed |  cert_path:  |   
mixed |  key_path:  |   
mixed |  crl_path:  |   
mixed |  cacert_path:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_abortar_transaccion)
abortar_transaccion [línea 777]
  

|  `mixed abortar_transaccion(         )`  
---  
  

Ejecuta un ROLLBACK en la conexión
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_abrir_transaccion)
abrir_transaccion [línea 768]
  

|  `mixed abrir_transaccion(         )`  
---  
  

Ejecuta un BEGIN TRANSACTION en la conexión
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_activar_registro_consulta)
activar_registro_consulta [línea 256]
  

|  `mixed activar_registro_consulta(                                                      [bool                 desactivar_consulta = false ]                ,                                              [bool                 activar = true ]                                    )`  
---  
  

Activa/desactiva el resgistro de los comandos de consulta.
Parámetros:  
bool |  desactivar_consulta:  |   
---|---|---  
bool |  activar:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_activar_registro_ejecucion)
activar_registro_ejecucion [línea 245]
  

|  `mixed activar_registro_ejecucion(                                                      [bool                 desactivar_ejecucion = false ]                ,                                              [bool                 activar = true ]                                    )`  
---  
  

Activa/desactiva el resgistro de los comandos de ejecución.
Parámetros:  
bool |  desactivar_ejecucion:  |   
---|---|---  
bool |  activar:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_cerrar_transaccion)
cerrar_transaccion [línea 786]
  

|  `mixed cerrar_transaccion(         )`  
---  
  

Ejecuta un COMMIT en la conexión
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_conectar)
conectar [línea 101]
  

|  `mixed conectar(         )`  
---  
  

Crea una conexion a la base
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_consultar)
consultar [línea 442]
  

|  `array consultar(                                                      string                 sql                ,                                              [string                 tipo_fetch = toba_db_fetch_asoc ]                                    )`  
---  
  

Ejecuta una consulta sql
Parámetros:  
string |  sql:  |   
---|---|---  
string |  tipo_fetch:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_consultar_fila)
consultar_fila [línea 482]
  

|  `array consultar_fila(                                                      string                 sql                ,                                              [string                 tipo_fetch = toba_db_fetch_asoc ]                ,                                              [mixed                 lanzar_excepcion = true ]                                    )`  
---  
  

Ejecuta una consulta sql y retorna la primer fila del resultado.
Parámetros:  
string |  sql:  |   
---|---|---  
string |  tipo_fetch:  |   
mixed |  lanzar_excepcion:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_crear_lenguaje_procedural)
crear_lenguaje_procedural [línea 356]
  

|  `mixed crear_lenguaje_procedural(         )`  
---  
  

Crea el lenguaje plpgsql unicamente si el mismo aun no existe para la base de datos.
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_destruir)
destruir [línea 92]
  

|  `mixed destruir(         )`  
---  
  

Libera la conexión a la base
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_dsn_parameters_implode)
dsn_parameters_implode [línea 147]
  

|  `string dsn_parameters_implode(                                                      string                 delimitador                ,                                              array                 arreglo                                    )`  
---  
  

Recibe un arreglo asociativo de parametros y arma el string para el DSN con el delimitador provisto
Parámetros:  
string |  delimitador:  |   
---|---|---  
array |  arreglo:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_ejecutar)
ejecutar [línea 365]
  

|  `mixed ejecutar(                                                      mixed                 sql                                    )`  
---  
  

Ejecuta un comando sql o un conjunto de ellos
Parámetros:  
mixed |  sql:  |   
---|---|---  
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_ejecutar_archivo)
ejecutar_archivo [línea 534]
  

|  `mixed ejecutar_archivo(                                                      string                 archivo                                    )`  
---  
  

Ejecuta los comandos disponibles en un archivo
Parámetros:  
string |  archivo:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_ejecutar_transaccion)
ejecutar_transaccion [línea 797]
  

|  `mixed ejecutar_transaccion(                                                      mixed                 sentencias_sql                                    )`  
---  
  

Ejecuta un conjunto de comandos dentro de una transacción En caso de error en algún comando la aborta
Parámetros:  
mixed |  sentencias_sql:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_es_campo_candidato_descripcion)
![](https://documentacion.siu.edu.ar/toba/api/img/candado.png) es_campo_candidato_descripcion [línea 1101]
  

|  `mixed es_campo_candidato_descripcion(                                                      array                 campo                                    )`  
---  
  

Determina si la definición de un campo de una tabla es un campo descripción
Parámetros:  
array |  campo:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_exportar_registro)
exportar_registro [línea 267]
  

|  `mixed exportar_registro(                                                      [string                 archivo_ejecucion = '' ]                ,                                              [string                 archivo_consulta = '' ]                                    )`  
---  
  

Exporta el registro de los comandos de ejecución y consulta a archivos.
Parámetros:  
string |  archivo_ejecucion:  |   
---|---|---  
string |  archivo_consulta:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_definicion_columnas)
get_definicion_columnas [línea 854]
  

|  `mixed get_definicion_columnas(                                                      string                 tabla                                    )`  
---  
  

Retorna la lista de definicion de columnas para la tabla en cuestion, implementado en los hijos
Parámetros:  
string |  tabla:  |   
---|---|---  
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_dsn)
get_dsn [línea 815]
  

|  `string get_dsn(         )`  
---  
  

Retorna el dsn necesario para conectar con PDO
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_error_toba)
get_error_toba [línea 1173]
  

|  `mixed get_error_toba(                                                      mixed                 codigo                ,                                              string                 descripcion                                    )`  
---  
  

Mapea el error de la base al modulo de mensajes del toba (implementado en los hijos)
Parámetros:  
mixed |  codigo:  |   
---|---|---  
string |  descripcion:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_info_debug)
get_info_debug [línea 231]
  

|  `array get_info_debug(         )`  
---  
  

Retorna un arreglo con informacion de las distintas consultas/comandos ejecutados Requiere haber activado el modo debug con set_modo_debug
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_manejador_auditoria)
get_manejador_auditoria [línea 1190]
  

|  `object get_manejador_auditoria(                                                      [string                 schema_modelo = 'public' ]                ,                                              [string                 schema_auditoria = 'public_auditoria' ]                ,                                              [string                 schema_toba = null ]                                    )`  
---  
  

Devuelve una instancia del manejador de auditoria para este motor de base de datos ventana de extension en los hijos
Parámetros:  
string |  schema_modelo:  |   
---|---|---  
string |  schema_auditoria:  |   
string |  schema_toba:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_opciones_sql_campo_externo)
get_opciones_sql_campo_externo [línea 1066]
  

|  `array get_opciones_sql_campo_externo(                                                      string                 campo                                    )`  
---  
  

Determina la sql,clave y desc de un campo externo de una tabla Remonta N-niveles de indireccion de FKs
Parámetros:  
string |  campo:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_parametros)
get_parametros [línea 131]
  

|  `array get_parametros(         )`  
---  
  

Retorna los parámetros con los que fue construida la conexión
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_pdo)
get_pdo [línea 122]
  

|  `\PDO get_pdo(         )`  
---  
  

Retorna una referencia al objeto PDO interno
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_semantica_valor_defecto)
get_semantica_valor_defecto [línea 328]
  

|  `mixed get_semantica_valor_defecto(         )`  
---  
  

Devuelve el valor que es considerado por el motor para asignar el valor Default en la base.
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_separador_comentarios)
get_separador_comentarios [línea 1198]
  

|  `mixed get_separador_comentarios(         )`  
---  
  

Retorna una ER para quitar comentarios de la SQL
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_sql_carga_descripciones)
get_sql_carga_descripciones [línea 1042]
  

|  `mixed get_sql_carga_descripciones(                                                      string                 tabla                                    )`  
---  
  

Dada una tabla retorna la SQL que relaciona las claves con las descripciones
Parámetros:  
string |  tabla:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_sql_carga_tabla)
get_sql_carga_tabla [línea 969]
  

|  `mixed get_sql_carga_tabla(                                                      string                 tabla                                    )`  
---  
  

Dada una tabla retorna la SQL de carga de la tabla y sus campos cosméticos remontando referencias usando joins
Parámetros:  
string |  tabla:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_get_tipo_datos_generico)
get_tipo_datos_generico [línea 863]
  

|  `mixed get_tipo_datos_generico(                                                      mixed                 tipo                                    )`  
---  
  

Mapea un tipo de datos especifico de un motor a uno generico de toba Adaptado de ADOdb
Parámetros:  
mixed |  tipo:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_hay_datos)
hay_datos [línea 524]
  

|  `bool hay_datos(                                                      string                 sql                                    )`  
---  
  

Ejecuta una consulta sql y retorna true si existen datos Es útil cuando solo se quiere saber si una condicion se cumple o no en la base
Parámetros:  
string |  sql:  |   
---|---|---  
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_quote)
quote [línea 338]
  

|  `mixed quote(                                                      mixed                 dato                                    )`  
---  
  

Convierte un string a una representación segura para el motor. Evita la inyección de código malicioso dentro de la sentencia SQL
Parámetros:  
mixed |  dato:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_recuperar_secuencia)
recuperar_secuencia [línea 824]
  

|  `string recuperar_secuencia(                                                      mixed                 secuencia                                    )`  
---  
  

Retorna el valor de un campo SERIAL
Parámetros:  
mixed |  secuencia:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_reset_info_debug)
reset_info_debug [línea 172]
  

|  `mixed reset_info_debug(         )`  
---  
  

Borra informacion de debug guardada
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_retrasar_constraints)
retrasar_constraints [línea 841]
  

|  `mixed retrasar_constraints(         )`  
---  
  

Fuerza a que los chequeos de CONSTRAINTS de la transacción en curso se hagan al finalizar la misma
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_retrazar_constraints)
retrazar_constraints [línea 833]
  

|  `mixed retrazar_constraints(         )`  
---  
  

Fuerza a que los chequeos de CONSTRAINTS de la transacción en curso se hagan al finalizar la misma
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_sentencia)
sentencia [línea 416]
  

|  `mixed sentencia(                                                      string                 sql                ,                                              [mixed                 parametros = null ]                                    )`  
---  
  

Crea una PDO_STATEMENT y lo ejecuta.
Parámetros:  
string |  sql:  |   
---|---|---  
mixed |  parametros:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_sentencia_agregar_binarios)
sentencia_agregar_binarios [línea 589]
  

|  `mixed sentencia_agregar_binarios(                                                      mixed                 id                ,                                              [mixed                 binarios = array() ]                                    )`  
---  
  

Agrega datos binarios a una sentencia SQL preparada con 'preparar_sentencia'
Parámetros:  
mixed |  id:  |   
---|---|---  
mixed |  binarios:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_sentencia_cantidad_afectados)
sentencia_cantidad_afectados [línea 753]
  

|  `int sentencia_cantidad_afectados(                                                      mixed                 id                                    )`  
---  
  

Retorna las filas afectadas por una sentencia
Parámetros:  
mixed |  id:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_sentencia_consultar)
sentencia_consultar [línea 662]
  

|  `array sentencia_consultar(                                                      mixed                 id                ,                                              [mixed                 parametros = null ]                ,                                              [string                 tipo_fetch = toba_db_fetch_asoc ]                                    )`  
---  
  

Ejecuta una sentencia SQL preparada con 'preparar_sentencia'.
Parámetros:  
mixed |  id:  |   
---|---|---  
mixed |  parametros:  |   
string |  tipo_fetch:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_sentencia_consultar_fila)
sentencia_consultar_fila [línea 701]
  

|  `array sentencia_consultar_fila(                                                      mixed                 id                ,                                              [mixed                 parametros = null ]                ,                                              [string                 tipo_fetch = toba_db_fetch_asoc ]                ,                                              [mixed                 lanzar_excepcion = true ]                                    )`  
---  
  

Ejecuta una sentencia SQL preparada con 'preparar_sentencia' y retorna la primer fila del resultado
Parámetros:  
mixed |  id:  |   
---|---|---  
mixed |  parametros:  |   
string |  tipo_fetch:  |   
mixed |  lanzar_excepcion:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_sentencia_datos)
sentencia_datos [línea 736]
  

|  `array sentencia_datos(                                                      mixed                 id                ,                                              [string                 tipo_fetch = toba_db_fetch_asoc ]                                    )`  
---  
  

Retorna un formato recordset a partir de una sentencia ejecutada
Parámetros:  
mixed |  id:  |   
---|---|---  
string |  tipo_fetch:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_sentencia_ejecutar)
sentencia_ejecutar [línea 623]
  

|  `int sentencia_ejecutar(                                                      mixed                 id                ,                                              [mixed                 parametros = null ]                                    )`  
---  
  

Ejecuta una sentencia SQL preparada con 'preparar_sentencia'.
Parámetros:  
mixed |  id:  |   
---|---|---  
mixed |  parametros:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_sentencia_eliminar)
sentencia_eliminar [línea 610]
  

|  `mixed sentencia_eliminar(                                                      int                 id                                    )`  
---  
  

Quita una SQL del arreglo de sentencias.
Parámetros:  
int |  id:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_sentencia_preparar)
sentencia_preparar [línea 567]
  

|  `int sentencia_preparar(                                                      string                 sql                ,                                              [array                 opciones = array() ]                                    )`  
---  
  

Prepara una sentencia para su ejecucion posterior.
Parámetros:  
string |  sql:  |   
---|---|---  
array |  opciones:  |   
  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_set_logger)
set_logger [línea 181]
  

|  `mixed set_logger(                                                      \toba_logger                 log                                    )`  
---  
  

Setea un objeto que maneja el log
Parámetros:  
\toba_logger |  log:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_set_modo_debug)
set_modo_debug [línea 163]
  

|  `mixed set_modo_debug(                                                      [mixed                 debug = true ]                ,                                              [bool                 loguear = true ]                                    )`  
---  
  

Cuando la conexión esta en modo debug se imprime cada consulta/comando realizado
Parámetros:  
mixed |  debug:  |   
---|---|---  
bool |  loguear:  |   
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_set_parser_errores)
set_parser_errores [línea 84]
  

|  `mixed set_parser_errores(                                                      \toba_parser_error_db                 parser                                    )`  
---  
  

Indica cual es la clase que parseara los errores SQL
Parámetros:  
\toba_parser_error_db |  parser:  |   
---|---|---  
  
  
  
  
  

[](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html#method_ultimo_insert_id)
ultimo_insert_id [línea 551]
  

|  `mixed ultimo_insert_id(                                                      [string                 secuencia = null ]                                    )`  
---  
  

Devuelve el id del último insert en la base. Si el motor es postgres se debe indicar la secuencia correspondiente para tener resultados significativos
Parámetros:  
string |  secuencia:  |   
---|---|---  
  
  
  
  
  
  
* * *
Desarrollado por [SIU](http://www.siu.edu.ar).   
Documentación generada con [phpDocumentor](https://documentacion.siu.edu.ar/toba/api/classes/toba-db.html)
  *[toba_admin_fuentes]: \toba_admin_fuentes
  *[toba_auditoria_tablas_postgres]: \toba_auditoria_tablas_postgres
  *[toba_db]: \toba_db
  *[toba_fuente_datos]: \toba_fuente_datos
  *[toba_info_relacion_entre_tablas]: \toba_info_relacion_entre_tablas
  *[toba_mensajes]: \toba_mensajes
  *[toba_db_informix]: \toba_db_informix
  *[toba_db_mysql]: \toba_db_mysql
  *[toba_db_odbc]: \toba_db_odbc
  *[toba_db_postgres7]: \toba_db_postgres7
  *[toba_db_sqlserver]: \toba_db_sqlserver
  *[toba_parser_error_db]: \toba_parser_error_db
  *[toba_parser_error_db_postgres7]: \toba_parser_error_db_postgres7
