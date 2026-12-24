# D · Portal empresarial e intranet

**Finalidad:** comunicación interna, gestión documental, aprobaciones y
directorio de empleados. Usuarios **internos** de una sola empresa.

## Cuándo NO usar esto

Si quien entra es un cliente externo, es tipo C. La diferencia no es técnica: es
que aquí el usuario ya existe en el directorio de la empresa y allí no.

## Arquitectura

**Orientada a servicios + inicio de sesión único.** Se integra con el inicio de
sesión que la empresa ya usa.

| | |
|---|---|
| Identidad | Google Workspace o Microsoft Entra ID, vía SSO |
| Backend | Modular, por área funcional |
| Base de datos | PostgreSQL |
| Documentos | Almacenamiento de objetos con control de acceso |

## Estructura

```
modules/
  directorio/         Quién es quién, su área y a quién reporta
  documentos/         Qué versión está vigente y quién la aprobó
  aprobaciones/       Quién aprueba, en qué orden y qué pasa si no responde
  comunicados/        Avisos internos y a quién llegan
integrations/
  sso/                Único punto de entrada de identidad
```

## Regla de oro, y es una sola

> **No reinventes el sistema de usuarios y contraseñas.**

Se conecta al directorio de la empresa desde el día uno. Si montas usuarios
propios, el día que despidan a alguien va a seguir teniendo acceso, porque nadie
se acuerda de tu sistema. Eso es un hallazgo de auditoría, y es tuyo.

## Extras propios de este tipo

| Extra | Por qué |
|---|---|
| **Búsqueda interna** | Sobre documentos, personas y comunicados. Una intranet sin buscador es una carpeta compartida con más pasos |
| **Flujos de aprobación** | Quién aprueba qué, en qué orden, y qué pasa si no responde |
| **Control de versiones documental** | Qué versión está vigente y quién la aprobó |

## Diseño

Funcional y rápido. Se usa para trabajar, así que la productividad va antes que el
impacto visual.

## Por qué se plantilla mal

Cada intranet refleja la estructura y los vicios de su empresa. Se puede
reutilizar el andamiaje (SSO, documentos, búsqueda), pero los flujos de
aprobación son únicos de cada cliente. **Presupuestar una intranet como si fuera
una plantilla es cómo se pierde dinero en este rubro.**
