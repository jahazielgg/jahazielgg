# IN-Market | Agentic Commerce

**Un asistente que convierte una intención de compra en un plan verificable y acciones autorizadas.**

Proyecto independiente de ingeniería de software. IN-Market explora cómo combinar modelos de lenguaje con servicios transaccionales sin entregar al modelo la autoridad de efectuar compras por sí solo.

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-111111?style=flat-square)
![DDD](https://img.shields.io/badge/Architecture-DDD-49678D?style=flat-square)
![Ed25519](https://img.shields.io/badge/Authorization-Ed25519-49678D?style=flat-square)

## El problema

Una petición como «organiza un viaje dentro de mi presupuesto» puede requerir buscar ofertas en proveedores distintos, comparar condiciones, calcular totales y coordinar acciones que tienen consecuencias económicas. Un LLM puede interpretar la intención, pero no constituye por sí mismo una fuente fiable de precios, disponibilidad ni autorización.

IN-Market separa la flexibilidad del agente de la autoridad del sistema transaccional.

## Recorrido implementado

La documentación del MVP identifica dos recorridos implementados sobre el mismo orquestador y gateway: planificación de un viaje y una canasta de compra del mes. La interfaz permite expresar una intención, completar datos, revisar alternativas, solicitar ajustes y aprobar una selección antes de ejecutar o derivar acciones.

Todos los proveedores, clientes, precios y beneficios de la demo son simulados. No se presentan como integraciones comerciales reales ni compras efectuadas contra empresas reales.

```mermaid
flowchart TD
    U["Usuario: intención"] --> C["Conversación / agente"]
    C --> J["Journey y estado"]
    J --> P["Propuestas versionadas"]
    C --> Q["MCP: consultas de ofertas"]
    P --> Q
    Q --> S["Partner Sandbox"]
    P --> V["Validación determinística"]
    V --> H["Revisión y aprobación humana"]
    H --> M["Mandato firmado"]
    M --> R["Revalidación"]
    R --> X["MCP: comandos autorizados"]
    X --> S
    X --> O["Resultado por acción"]
    O --> J
    O --> A["Eventos y evidencia de auditoría"]
```

Diagrama lógico simplificado: el gateway intermedia el acceso al sandbox; la aprobación y la ejecución están gobernadas por el dominio, no por una llamada libre del LLM.

## Arquitectura de software

| Contexto | Responsabilidad |
| --- | --- |
| Conversación | Mensajes, interacción con el agente y delegación al flujo determinístico |
| Journey | Intención, datos necesarios, checkpoints, versión vigente y estado |
| Propuesta | Alternativas, totales, validaciones y snapshots versionados |
| Mandato y ejecución | Autorización firmada, revalidación y registro de acciones |
| Cliente | Contexto autorizado por finalidad |
| Atribución | Eventos de leads, conversiones y evidencia de auditoría |

El backend es un monolito modular en Python, organizado por bounded contexts. Los límites se expresan mediante contratos de aplicación y reglas de dependencias verificables con import-linter. El diseño documenta persistencia separada por contexto y un patrón outbox para publicar eventos. El gateway y el sandbox son servicios diferenciados del núcleo.

### Dos fronteras MCP

| Frontera | Qué permite | Qué no permite |
| --- | --- | --- |
| Consultas | Consultar ofertas, beneficios y disponibilidad | Modificar el estado del proveedor |
| Comandos | Solicitar acciones bajo un mandato válido | Ejecutar ítems, montos o condiciones que no fueron aprobados |

Los adaptadores traducen distintos formatos de proveedores a contratos canónicos. El catálogo de ofertas no se sustituye por respuestas generadas por el LLM.

## Decisiones de ingeniería

### 1. El agente propone; el sistema valida

El agente interpreta solicitudes y utiliza herramientas para preparar alternativas. Las reglas determinísticas comprueban existencia y vigencia de ofertas, stock, precio y presupuesto. Una propuesta inválida no se convierte automáticamente en una operación válida. Existe un camino determinístico de respaldo cuando el modelo no está disponible.

### 2. La aprobación se vincula con una versión concreta

La aprobación debe corresponder al estado y snapshot vigentes del plan. El mandato se firma con Ed25519 e incluye el alcance autorizado. Antes de ejecutar, el sistema vuelve a validar las condiciones; el modelo no puede ampliar unilateralmente la autorización.

### 3. Ejecución con idempotencia y resultados explícitos

Los comandos utilizan claves de idempotencia para reintentos. Cada acción registra su resultado: ejecutada, derivada al proveedor o fallida, entre otros estados del flujo. Un journey puede terminar parcialmente si algunas acciones no se completan. No se promete atomicidad de compras entre sistemas independientes.

### 4. Aprobación y ejecución del MVP

En el diseño vigente del MVP, la aprobación inicia la ejecución inmediatamente. No hay una etapa interactiva intermedia para revocar o editar el mandato concedido. Si cambian condiciones que requieren autorización adicional, debe obtenerse una nueva aprobación.

### 5. Simulación de proveedores

El sandbox permite desarrollar y probar escenarios sin depender de APIs reales. Los contratos, datos y respuestas de la demo no acreditan acuerdos comerciales ni acceso a sistemas de terceros.

## Ejemplos de escenarios de ingeniería

| Escenario ilustrativo | Comportamiento esperado del diseño |
| --- | --- |
| La oferta deja de estar disponible | Rechazar la acción o devolver un resultado parcial |
| El precio supera lo aprobado | Exigir una nueva autorización |
| El agente selecciona un producto inexistente | Rechazar la propuesta en la validación |
| Un proveedor no responde | Registrar el fallo y permitir reintentos idempotentes cuando proceda |
| Un ítem se deriva a un checkout externo | Informar la derivación, no afirmar que se pagó |
| El cliente aprueba una versión obsoleta | Rechazar la aprobación |

Estos ejemplos explican las reglas del sistema; no son resultados de pruebas ejecutadas para esta publicación.

## Trade-offs

- **Monolito modular:** preserva límites de dominio sin multiplicar servicios prematuramente; exige disciplina en los contratos y dependencias.
- **Agente con herramientas:** mejora la adaptabilidad a intenciones libres; requiere validación externa y evaluación de calidad.
- **Mandato firmado:** limita la autoridad de ejecución; no sustituye la revalidación de precios ni los controles de los proveedores.
- **Integraciones simuladas:** facilitan el desarrollo reproducible; no demuestran compatibilidad con APIs reales.

## Alcance de este repositorio

Este caso de estudio documenta la arquitectura y el comportamiento descrito en el proyecto original. No incluye su código propietario, endpoints privados, marcas de terceros, datos personales, credenciales ni contratos comerciales. No se afirma certificación de seguridad, rendimiento medido, disponibilidad comercial ni operación real con proveedores.

[Portafolio del autor](https://jahazielgpz-portfolio.vercel.app/)
