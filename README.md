# Backintrack

Backintrack es una aplicación móvil y web orientada a la gestión de equipaje durante giras y traslados logísticos. El sistema permite registrar, rastrear y verificar el movimiento de bultos mediante códigos QR, listas de carga (Packing Lists) y rutas logísticas, con el objetivo de reducir errores humanos, organizar la información en tiempo real y ofrecer trazabilidad total de cada equipaje.

## Objetivos de la solución

- Digitalizar el control de bultos a lo largo de rutas logísticas complejas.
- Reducir pérdidas y errores por mala identificación o documentación incompleta.
- Facilitar auditorías de trazabilidad con información consolidada por ruta, usuario y ubicación GPS.
- Proveer una interfaz optimizada para uso en campo, con navegación ágil y componentes visuales consistentes.

## Público objetivo

- Empresas de touring musical o artístico.
- Operadores logísticos especializados en traslados temporales de equipamiento.
- Equipos de producción que gestionan inventarios móviles.

---

## Arquitectura propuesta

### Visión general

```
┌────────────────────┐         ┌─────────────────────┐
│  Aplicación móvil  │◀───────▶│  API GraphQL/REST   │
│  (React Native)    │         │  (Node.js + NestJS)  │
└────────────────────┘         └─────────────────────┘
           ▲                               ▲
           │                               │
           ▼                               ▼
┌────────────────────┐         ┌─────────────────────┐
│ Web Admin Console  │◀───────▶│   Base de datos     │
│ (React + Next.js)  │         │ (PostgreSQL + PostGIS)
└────────────────────┘         └─────────────────────┘
                     ▲
                     │
                     ▼
              ┌──────────────┐
              │ Servicios de │
              │ almacenamiento│
              │  (S3/GCS)     │
              └──────────────┘
```

- **Frontend móvil**: React Native + Expo para aprovechar cámara, GPS y notificaciones push.
- **Frontend web**: Next.js para panel administrativo, dashboards y gestión masiva de datos.
- **Backend**: NestJS sobre Node.js con API híbrida GraphQL/REST y WebSockets para actualizaciones en tiempo real.
- **Base de datos**: PostgreSQL con extensión PostGIS para almacenar coordenadas GPS y ejecutar consultas geoespaciales.
- **Autenticación**: OAuth 2.0/OpenID Connect (Auth0 o Keycloak) con soporte MFA opcional.
- **Infraestructura**: Despliegue sobre contenedores (Docker + Kubernetes), balanceo de carga, CDN para assets.

### Servicios y módulos backend

| Módulo | Responsabilidades clave |
| ------ | ----------------------- |
| `auth` | Gestión de usuarios, roles (operador, supervisor, admin) y permisos RBAC. |
| `baggage` | CRUD de bultos, generación de códigos QR, cálculo de volumen, historial de modificaciones. |
| `packing-lists` | Agrupación de bultos, cálculo de métricas agregadas, validaciones de escaneo. |
| `routes` | Creación y seguimiento de rutas con datos de origen/destino, asociación obligatoria de Packing List. |
| `scans` | Registro de check-in/check-out con timestamp, GPS y usuario, control de duplicados. |
| `notifications` | Alertas push o correo ante inconsistencias (bulto faltante, exceso de peso, ruta eliminada). |
| `reports` | Generación de reportes PDF/CSV con métricas de rutas, estados de bultos y auditoría de escaneos. |

### Modelo de datos (resumen)

```mermaid
erDiagram
    USER ||--o{ SCAN : realiza
    USER {
        uuid id
        string nombre
        string email
        string rol
    }

    BAGGAGE ||--o{ PACKINGLISTITEM : pertenece
    BAGGAGE {
        uuid id
        string nombre
        string detalle
        numeric peso
        numeric medida_x
        numeric medida_y
        numeric medida_z
        numeric volumen
        string qr_codigo
        timestamp creado_en
        timestamp actualizado_en
    }

    PACKINGLIST ||--o{ PACKINGLISTITEM : contiene
    PACKINGLIST {
        uuid id
        string nombre
        string descripcion
        numeric peso_total
        numeric volumen_total
        timestamp creado_en
    }

    PACKINGLISTITEM {
        uuid id
        uuid packing_list_id
        uuid baggage_id
    }

    ROUTE ||--|| PACKINGLIST : usa
    ROUTE ||--o{ SCAN : registra
    ROUTE {
        uuid id
        string estado
        date fecha_salida
        date fecha_llegada
        string pais_salida
        string provincia_salida
        string ciudad_salida
        string sitio_salida
        string pais_llegada
        string provincia_llegada
        string ciudad_llegada
        string sitio_llegada
        uuid packing_list_id
        timestamp creado_en
        timestamp actualizado_en
    }

    SCAN {
        uuid id
        uuid route_id
        uuid packing_list_id
        uuid baggage_id
        uuid usuario_id
        enum tipo // CHECK_IN | CHECK_OUT
        timestamp realizado_en
        geometry ubicacion_gps
    }
```

---

## Flujos funcionales

### Gestión de equipaje
1. Operador crea un bulto desde la app móvil o panel web.
2. Se validan campos de peso y medidas como numéricos (expresiones regulares o validaciones de esquema).
3. El sistema calcula el volumen (`volumen = X * Y * Z`) y genera un QR único (UUID codificado).
4. Se muestra el QR para imprimir o compartir. El bulto puede editarse o eliminarse mientras no pertenezca a una ruta en tránsito.

### Packing Lists
1. Desde el panel o app, el usuario selecciona bultos y crea una Packing List.
2. La interfaz muestra automáticamente el peso y volumen total, con advertencias si superan límites definidos por la ruta.
3. Las listas pueden editarse (agregar/eliminar bultos) y duplicarse para nuevas rutas.

### Rutas logísticas
1. Usuario crea una ruta especificando origen y destino (país, provincia, ciudad, sitio) y fechas de salida/llegada.
2. El selector de fechas bloquea automáticamente cualquier llegada anterior a la salida.
3. Se debe asociar una Packing List existente; la ruta queda en estado `planificada`.
4. Al activarla, se notifica a los operadores y se habilita el escaneo.
5. Si se elimina una ruta activa, se pasa automáticamente a estado `cancelada` y se notifica a los usuarios.

### Escaneo (Check-In / Check-Out)
- Modo escáner accesible desde la app móvil con botones grandes y tipografía de alto contraste.
- Se muestra el nombre del Packing List activo en la cabecera y la ruta actual en el pie de la pantalla.
- El escaneo usa la cámara (librería Expo BarcodeScanner) y valida el QR.
- Se registra el tipo de operación, timestamp, GPS (a través de APIs nativas) y usuario.
- Un contador indica bultos escaneados vs. faltantes. Un botón "Ver lista" abre un pop-up sobre la misma pantalla con el detalle del Packing List, resaltando los bultos escaneados.
- Se impide avanzar si se detectan duplicados o un bulto que no pertenece a la lista.

### Consulta y trazabilidad
- Lista de rutas con filtros por estado, fecha y ubicación. Cada ruta muestra botón "Ver escaneos".
- Al abrir una ruta, se despliega cronología de escaneos con datos de usuario, hora y posición GPS (mapa incorporado).
- Vista de Packing Lists con opciones de edición y duplicado.
- Gestión de equipajes con visualización del QR, opción de descargar/compartir y registro histórico de modificaciones.

---

## Diseño de interfaz

- **Paleta de colores**: contraste alto (fondo oscuro, botones naranja/azul brillante, texto blanco). 
- **Tipografía**: Sans-serif legible (Roboto, Open Sans). Tamaño mínimo 18px en móvil para uso en campo.
- **Botones**: Grandes, cubren ancho total, iconografía clara.
- **Componentes unificados**: DatePicker custom compartido entre app y web; inputs numéricos con teclado numérico forzado.
- **Pop-ups**: Uso de bottom sheets para mostrar Packing List sin abandonar el modo escáner.
- **Indicadores**: Barra de progreso para porcentaje de bultos escaneados; badges de color según estado (pendiente, completo, faltante).

### Pantallas clave (móvil)

1. **Dashboard**: Ruta activa, avance del escaneo, accesos rápidos.
2. **Detalle de ruta**: Origen/destino, fechas, packing list asociado.
3. **Modo escáner**: Vista de cámara, contador, pop-up de lista.
4. **Gestión de bultos**: Lista con tarjetas, botón "Agregar".
5. **Formulario de bulto**: Campos numéricos, cálculo en vivo de volumen, QR generado tras guardar.

### Pantallas clave (web)

- **Panel de rutas** con tablero Kanban (planificada, activa, completada, cancelada).
- **Editor de Packing List** con arrastrar/soltar bultos.
- **Gestión de usuarios** y roles.
- **Reportes** descargables.

---

## Consideraciones técnicas

- **Validación estricta**: Uso de DTOs en backend (class-validator) y esquemas Zod/Yup en frontend. Inputs numéricos con máscara y conversión server-side.
- **Sincronización offline**: App móvil guarda escaneos en cola local (SQLite/AsyncStorage). Al reconectarse, sincroniza con backend resolviendo conflictos mediante timestamps.
- **Seguridad**: Códigos QR contienen UUID firmados con JWT corto y verificación server-side para evitar falsificaciones. Comunicación cifrada (HTTPS). Logs de auditoría.
- **Observabilidad**: Métricas (Prometheus), logging centralizado (ELK), monitoreo de rutas críticas.
- **Testing**: Pruebas unitarias y e2e (Jest, Cypress), pruebas de campo con dispositivos reales.

---

## Roadmap inicial

1. Definir diseño UX detallado y prototipos Figma.
2. Implementar backend NestJS con módulos base y autenticación.
3. Desarrollar app móvil con flujos de escaneo y gestión básica.
4. Crear panel web con foco en rutas y packing lists.
5. Integrar notificaciones push y reportes avanzados.
6. Desplegar en ambiente staging y ejecutar pruebas piloto.

---

## Métricas de éxito

- Reducción ≥50% de errores de registro manual en los primeros tres meses.
- 100% de bultos con trazabilidad completa (escaneos de entrada y salida) por ruta.
- Tiempos de carga de vistas críticas < 2 segundos en campo.
- Disponibilidad del sistema ≥99.5% mensual.

Backintrack centraliza la gestión de equipaje y brinda una herramienta robusta para equipos que necesitan visibilidad en tiempo real durante sus operaciones logísticas.
