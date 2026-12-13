[English](CONTRIBUTING.md) · **Español**

# Cómo contribuir

Gracias por sumarte. Esta guía aplica a todos los repos de `clawdito-ai` que no tengan una propia.

## Formas de aportar

- **Reportar un problema:** abrí un issue con la plantilla *Bug*.
- **Pedir un rubro:** usá la plantilla *Pedido de rubro*. Si ya existe un pedido parecido, sumá tu 👍 en vez de abrir otro.
- **Mejorar un agente existente:** abrí un pull request en el repo de ese agente.
- **Publicar un agente nuevo:** abrí un issue con la plantilla *Nuevo agente* para coordinar antes de empezar.

## Pull requests

1. Hacé un fork del repo y trabajá en una rama propia.
2. Un PR por cambio. Explicá qué cambia y por qué.
3. Si cambiás el comportamiento del agente, actualizá su documentación.
4. Probá el cambio en una instalación propia antes de abrir el PR.
5. El constructor del agente revisa y decide si se integra.

## Seguridad y datos

- **Nunca** subas credenciales, tokens, claves de API, números de teléfono ni datos de clientes. Usá `.env` (fuera de git) y dejá un `.env.example` con valores ficticios.
- Si subiste un secreto por error, avisá enseguida y rotalo: borrarlo del último commit no alcanza, queda en el historial.
- Para reportar una vulnerabilidad, ver [SECURITY.es.md](SECURITY.es.md).

## Publicar un agente nuevo

Un agente del ecosistema debería incluir:

- README con qué hace, para qué rubro y cómo se instala.
- `.env.example` con todas las variables necesarias.
- Archivos del workspace de OpenClaw (`AGENTS.md`, `SOUL.md`, `TOOLS.md`) y sus skills.
- Licencia indicada en el repo.
- Constructor responsable identificado.

Una vez revisado, se suma al catálogo.

## Idioma

El idioma principal del ecosistema es el inglés, pero los issues y PRs en español son bienvenidos. La documentación de cada agente debería estar al menos en inglés.
