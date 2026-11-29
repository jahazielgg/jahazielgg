# Pulso | Content engineering workspace

Pulso es una herramienta personal para organizar referencias, analizar métricas, planificar contenidos y producir piezas audiovisuales de forma programática.

## Arquitectura

```mermaid
flowchart LR
    A[Referencias] --> B[Bandeja]
    C[TikTok Display API] --> D[Snapshots de métricas]
    D --> E[Análisis]
    B --> E
    E --> F[Propuestas y planificación]
    F --> G[Revisión humana]
    G --> H[Studio Remotion]
    I[Workspace autenticado] <--> B
    I <--> F
```

| Componente | Responsabilidad |
|---|---|
| Frontend Vite | Interfaz del espacio de trabajo |
| Backend Supabase | Autenticación, control de acceso, métricas y estado |
| Agente | Análisis de referencias, validación de propuestas y planes |
| Studio Remotion | Composición y renderizado de video con código |

## Decisiones técnicas

**Métricas con cobertura explícita.** La integración OAuth de TikTok utiliza la Display API y snapshots periódicos. Las ventanas de rendimiento se derivan cuando hay suficiente historial; no se imputan retención, fuentes de tráfico ni métricas que la API no proporciona.

**Estado vivo frente a snapshots.** El workspace autenticado es la fuente de verdad. Los archivos exportados sirven para análisis reproducible, no sustituyen los datos activos.

**Agentes con revisión.** La lógica de planificación trabaja con entradas verificadas y genera propuestas. Los planes confirmados o editados por el usuario no se sobrescriben automáticamente. La persistencia debe verificarse antes de declarar una solicitud completada.

**Producción audiovisual programática.** El estudio usa Remotion para componer y renderizar video. La revisión visual y los activos autorizados siguen siendo necesarios.

## Límites

Herramienta personal en evolución, no un SaaS público. No se publican métricas personales, tokens, cookies, bandeja de referencias, guiones privados ni código de integración. El diagrama resume componentes implementados, no garantiza que todo el flujo sea autónomo ni que todas las integraciones estén disponibles.

[Portafolio](https://jahazielgpz-portfolio.vercel.app/)
