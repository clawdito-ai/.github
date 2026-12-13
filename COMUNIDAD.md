[English](COMMUNITY.md) · **Español**

# Reglas del ecosistema Clawdito

> **Estado: borrador.** Este documento describe cómo queremos que funcione el ecosistema. Las secciones marcadas como *propuesta* todavía no están decididas y pueden cambiar.

## 1. Qué es Clawdito

Un ecosistema de agentes de IA de código abierto, construidos sobre [OpenClaw](https://github.com/openclaw/openclaw), para que negocios que hoy no acceden a la IA puedan usarla.

El código es común. Cada persona puede tomar un agente, mejorarlo y comercializarlo en su rubro o su zona. Nadie tiene que pasar por el núcleo de Clawdito para trabajar.

## 2. Roles

**Constructor.** Crea el agente de un rubro y lo mantiene: corrige errores, revisa aportes y decide su rumbo. Es la referencia de ese rubro dentro de la comunidad.

**Implementador.** Instala, configura y adapta agentes publicados para negocios concretos. Puede cobrar por su trabajo; el precio y las condiciones los acuerda directamente con el negocio.

**Negocio.** Usa un agente. Puede levantarlo por su cuenta, contratar a un implementador o usar la plataforma gestionada.

**Núcleo Clawdito.** Mantiene la base común (`clawdito-core`), la plantilla de agentes, estas reglas, el catálogo y la plataforma de hosting.

Una persona puede tener varios roles a la vez.

## 3. Qué se comparte

- El código de cada agente vive en su propio repo dentro de la organización `clawdito-ai` (o en el de su constructor, enlazado desde el catálogo).
- Las mejoras deberían volver al repo del agente para que las aproveche todo el ecosistema.
- La configuración y los datos de cada negocio **no** se comparten: cada instalación es privada.

## 4. Licencia — *propuesta*

Proponemos **AGPL-3.0** para los agentes del ecosistema:

- Cualquiera puede usar, modificar y comercializar el agente.
- Quien lo ofrezca como servicio a terceros tiene que publicar las modificaciones que haya hecho.
- Así las mejoras vuelven a la comunidad en lugar de quedar cerradas.

La alternativa en discusión es **MIT**, que permite cerrar el código modificado. Hasta que se decida, cada repo indicará su licencia.

OpenClaw, la base sobre la que se construye, tiene licencia MIT.

## 5. Marca

El código es abierto; el nombre **Clawdito** y su logo no. Ver [MARCA.md](MARCA.md).

## 6. Qué soporta el núcleo y qué no

**El núcleo se ocupa de:**
- `clawdito-core` y la plantilla de agentes.
- El catálogo y estas reglas.
- Los agentes que mantiene directamente.

**El núcleo no se ocupa de:**
- Instalaciones hechas por implementadores.
- Acuerdos comerciales entre implementadores y negocios.
- Agentes mantenidos por otros constructores (el soporte lo da su constructor).

## 7. Acuerdos comerciales

La comunidad conecta a negocios con implementadores, pero **no garantiza** el trabajo de nadie ni interviene en los pagos. Cada acuerdo es entre las partes.

## 8. Posibles fuentes de ingreso del núcleo — *ideas iniciales*

Para que el ecosistema sea sostenible, el núcleo podría ofrecer servicios pagos. **Ninguna de estas opciones está definida**; son posibilidades en evaluación:

- **Hosting gestionado:** correr agentes en la plataforma de Clawdito para negocios o implementadores que no quieran administrar servidores.
- **Soporte a implementadores:** soporte técnico pago para quienes implementan agentes en sus clientes.

Usar el código y comercializarlo seguirá siendo libre, con o sin estos servicios.

## 9. Convivencia

Ver el [código de conducta](CODE_OF_CONDUCT.es.md).
