[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextIntegration

> Este repositorio privado parte de la especificación del Framework. La implementación, la publicación y la preparación operativa requieren una revisión por separado. Se conservan el material y el historial originales del Framework.
>
> [Especificación original](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.md) · [Planificación y análisis](https://github.com/human-centered-computing/nextroadmap/tree/main/NextIntegration)

> **Estándar de localización:** El inglés es el idioma canónico, predeterminado y de respaldo. El selector ofrece las ocho versiones de la documentación. [Política de HCC](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## Dependencias del repositorio y del módulo

- **Repositorio de producto independiente:** [NextIntegration](https://github.com/human-centered-computing/nextintegration)
- [Catálogo de repositorios del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**Módulos y repositorios relacionados (referencias de diseño, no pruebas de integración en funcionamiento):**

- [NextID](https://github.com/human-centered-computing/nextid) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)
- [NextLog](https://github.com/human-centered-computing/nextlog) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextLog/README.md)
- [NextPerson](https://github.com/human-centered-computing/next-person) · [Especificación del Framework](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextPerson/README.md)
- [NextConfig](https://github.com/human-centered-computing/nextconfig)

## Propósito

Espacio de NextLife para conectores, integración de sistemas externos e intercambio interoperable de datos.

## Diseño y criterios de aceptación (propuesta)

Define contratos de interfaz versionados, mapeos, manejo de errores, reintentos y acceso seguro a servicios. No dupliques registros autorizados.

## Arquitectura

La configuración, las interfaces y las integraciones específicas de esta aplicación se mantienen aquí. Los componentes compartidos de código abierto de Core deben conservar su versionado independiente y referenciarse mediante el [catálogo central de Core](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md) en lugar de copiarse en este módulo.

## Trabajo existente

El repositorio personal NextLife contiene un [espacio de trabajo existente para la aplicación NextIntegration](https://github.com/muratdelen/NextLife/tree/main/apps/NextIntegration). Sirve de referencia para una evaluación y migración posteriores; **su código fuente y configuración no se han copiado aquí**. Revisa las dependencias, licencias, privacidad y secretos antes de cualquier migración.

**Estado:** Solo estructura documental; este repositorio aún no contiene la implementación migrada de la aplicación.
