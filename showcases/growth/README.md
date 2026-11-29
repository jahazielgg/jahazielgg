# Growth | Engineering case study

[Producto](https://growthapp.me) · [App Store](https://apps.apple.com/app/id6802515483) · [Portafolio](https://jahazielgpz-portfolio.vercel.app/)

<p align="center"><img src="https://raw.githubusercontent.com/jahazielgg/portfolio/main/assets/img/growth-mobile.webp" width="165" alt="Growth en iPhone"/> <img src="https://raw.githubusercontent.com/jahazielgg/portfolio/main/assets/img/growth-desktop.webp" width="420" alt="Growth en Mac"/></p>

## Producto y problema

Growth es una aplicación nativa de finanzas personales. Su objetivo es reducir la fricción de registrar transacciones y ofrecer una visión de cuánto dinero puede utilizarse antes del próximo ingreso.

La experiencia previa fue Smart Finance, una plantilla comercializada en Notion a través de Gumroad y TikTok: aproximadamente 2.200 ventas y US$18.000 en ingresos históricos, según el creador. Estas cifras no corresponden a Growth.

## Arquitectura

```mermaid
flowchart TD
    A[Atajos / Apple Pay] --> B[App Intents]
    M[Captura manual] --> C[Casos de uso]
    B --> C
    C --> D[Dominio financiero]
    D --> E[Persistencia local]
    E --> F[Sincronización cifrada]
    E --> G[Resumen autorizado]
    G --> H[Servidor MCP]
    I[Asistente compatible] -->|OAuth y permisos| H
    H -->|Solicitudes de operación| C
```

El diagrama es conceptual: las escrituras remotas se procesan en el dispositivo, no son acceso directo a su base de datos.

| Capa | Enfoque |
|---|---|
| Cliente nativo | Swift, SwiftUI, SwiftData; iPhone y Mac |
| Dominio | Módulos y casos de uso; separación de persistencia y presentación |
| Captura | App Intents y automatizaciones de Atajos configuradas por el usuario |
| Planificación | Cuentas, movimientos, pagos recurrentes, metas y proyecciones |
| Sincronización | CloudKit y Supabase; cifrado de registros |
| IA | MCP Streamable HTTP, OAuth 2.1, PKCE y permisos granulares |

### Captura y consistencia

El desafío no es solamente detectar un pago, sino convertirlo en una transacción coherente. El caso de uso de captura automática acepta la información disponible y evita asignar arbitrariamente una cuenta cuando faltan datos; una operación ambigua queda pendiente de revisión. No requiere APIs directas de bancos para el flujo Wallet/Atajos.

### Arquitectura local-first

El modelo financiero permanece en el cliente. El diseño separa dinero real, compromisos futuros, metas y preferencias de los cálculos derivados. Las proyecciones no son una segunda fuente de verdad.

### Acceso de asistentes

El usuario autoriza una conexión y el alcance de las herramientas. Las consultas utilizan un resumen limitado a los datos autorizados. El servidor puede descifrar ese resumen para atender solicitudes; no debe confundirse con el ledger completo cifrado. Las solicitudes de escritura se procesan por casos de uso del dispositivo. El diseño incluye revocación de conexiones y aprobación de permisos en la aplicación.

La documentación de noviembre de 2026 registra un recorrido completo con Claude. La compatibilidad de otros clientes, la renovación de tokens y las operaciones disponibles dependen de la versión desplegada; no se presentan aquí como verificaciones independientes.

### Trade-offs

| Decisión | Beneficio | Límite |
|---|---|---|
| Captura mediante Atajos | Reduce dependencia de integraciones bancarias | Requiere configuración y depende de la información disponible |
| Reglas en el dispositivo | Mantiene coherencia del dominio | Las operaciones remotas dependen de disponibilidad del dispositivo |
| Resumen de IA autorizado | Reduce exposición de datos | El resumen autorizado sí se procesa en servidor |
| Modularidad | Aísla responsabilidades | Aumenta la necesidad de contratos y pruebas de integración |

## Alcance

Caso de estudio de alto nivel. El código nativo y backend propietario siguen privados. No incluye datos de clientes, credenciales, configuración de producción ni detalles internos operativos. Las cifras comerciales son del producto anterior. Las imágenes provienen del portafolio del autor.
