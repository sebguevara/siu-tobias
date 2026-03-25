# SIU TOBA OVERVIEW

## CONTEXTO DEL DOCUMENTO
Este archivo contiene documentación consolidada sobre "siu_toba_overview".

---

# SKILL

---
name: SIU Toba Framework - Overview
description: |
  Documentación completa del framework SIU Toba (PHP). Incluye la referencia
  de API con todos los paquetes y clases del framework para desarrollo de
  aplicaciones web transaccionales. Fuente: documentacion.siu.edu.ar
---

# SIU Toba - Framework PHP

SIU Toba es un **Ambiente de Desarrollo Web** creado por el consorcio SIU
(Sistema de Información Universitaria) de Argentina. Permite construir
aplicaciones transaccionales basadas en PHP y PostgreSQL, utilizado
principalmente en universidades nacionales argentinas.

## Arquitectura del Framework

Toba se organiza en los siguientes **paquetes** principales:

| Paquete | Descripción |
|---------|-------------|
| **Centrales** | Núcleo del framework: modelo, errores, personalización, punto de montaje |
| **Componentes** | Elementos de UI: EFs (elementos de formulario), EIs (elementos de interfaz), filtros, negocio, persistencia |
| **consola** | Herramientas de línea de comando para administración |
| **Debug** | Utilidades de depuración |
| **Fuentes** | Acceso a datos: drivers de BD, parsers de errores |
| **SalidaGrafica** | Generación de gráficos y reportes |
| **Seguridad** | Autenticación, tipos de usuario, control de acceso |
| **SIUToba** | Core del framework y integración con Araí |
| **Varios** | Utilidades diversas |

## Estadísticas

- **Paquetes documentados:** 40
- **Clases documentadas:** 558
- **Fecha de scraping:** 2026-03-25

## Convenciones de Nombres

- Las clases del framework usan el prefijo `toba_` (ej: `toba_ef`, `toba_ci`)
- **EF** = Elemento de Formulario (campos de entrada)
- **EI** = Elemento de Interfaz (tablas, cuadros, etc.)
- **CI** = Controlador de Interfaz (lógica de UI)
- **CN** = Controlador de Negocio
- **CT** = Controlador de Transacción
- **DP** = Data Port (acceso a datos)

## Skills Disponibles

Para información detallada, consultar los siguientes skills:

- `siu_toba_componentes` - Componentes de UI (EFs, EIs, Filtros)
- `siu_toba_centrales` - Núcleo del framework
- `siu_toba_seguridad` - Sistema de seguridad y autenticación
- `siu_toba_fuentes` - Acceso a datos y drivers
- `siu_toba_clases_ref` - Referencia completa de clases

---

