# Arquitectura

🇬🇧 [[English|Architecture]]

Goliat separa la **recogida** (una Azure Function) de la **presentación** (una aplicación Next.js con PostgreSQL). Ambas se comunican mediante un único documento JSON versionado en Blob Storage.

```text
Azure Function (timer / cola / HTTP autenticado)
        │  Resource Graph + ARM, identidad administrada
        ▼
Blob Storage  ──  azure/latest.json (schemaVersion 2, ETag)
        │  identidad de solo lectura
        ▼
Backend Next.js  ──  normalizador → snapshot PostgreSQL (una transacción)
        │
        ▼
Panel (React, shadcn/ui, Recharts)  ──  login Entra ID o demo
        │
        └──  FinOps → Azure Cost Management (identidad del servidor, Cost Management Reader)
```

Los diagramas interactivos del flujo de la aplicación y del despliegue en Azure están en la [web](https://danieljsaldana.github.io/goliat-cloud-inventory/#how) y dentro del panel. Se generan con [Archify](https://github.com/tt-a1i/archify) a partir de [docs/architecture.json](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/architecture.json) y [docs/azure-deployment.json](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/azure-deployment.json).

## Componentes

| Componente      | Responsabilidad                                                                                                                       |
| --------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| Azure Function  | Recoge recursos con permisos Reader, construye y valida el JSON y lo publica con condición ETag. Consulta [[Colector de inventario]]. |
| Blob Storage    | Guarda `azure/latest.json`, los paquetes de despliegue y el estado de las operaciones de la Function.                                 |
| Backend Next.js | Descarga el blob, valida el contrato, normaliza 73 vistas y las publica en una transacción. Sirve APIs protegidas.                    |
| PostgreSQL      | Guarda los snapshots del inventario, los roles de Goliat y su auditoría.                                                              |
| Panel           | Interfaz React en español e inglés con gráficas, búsqueda, filtros y exportación.                                                     |

## Flujo de actualización manual

1. El botón **Actualizar** llama a `POST /api/inventory/azure/refresh/`.
2. El backend solicita una generación a la Function con un token de Entra (rol `Inventory.Generate`) y devuelve `202` con el ID de operación.
3. La interfaz consulta la operación hasta que pasa a `succeeded`.
4. El backend descarga el blob con el ETag confirmado, lo normaliza y lo guarda.
5. La interfaz recarga las vistas conservando suscripción, filtros y página.

Un **bloqueo advisory** de PostgreSQL permite una sola actualización manual a la vez entre todos los usuarios y réplicas. Una segunda petición recibe `409 refresh_busy`.

## Contrato de datos

La Function publica JSON UTF-8 con `schemaVersion: 2`:

```json
{
  "schemaVersion": 2,
  "provider": "azure",
  "generatedAt": "2026-10-09T05:00:00.000Z",
  "snapshot": {
    "catalog": [],
    "tagKeys": [],
    "reports": [],
    "totals": [],
    "tags": []
  }
}
```

- `reports` contiene **69 informes de origen**, todos obligatorios aunque estén vacíos.
- El backend deriva cuatro vistas más (suscripciones, totales de recursos y dos agrupaciones de etiquetas): **73 vistas** en total.
- Se rechazan versiones desconocidas e informes duplicados o ausentes.
- La descarga usa `If-Match` y `AZURE_MAX_OBJECT_MB`. Si el blob cambia durante la lectura o falla la validación, se conserva el snapshot anterior.

Contrato completo: [docs/backend.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/backend.md) y [docs/azure-function.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/azure-function.md).

## Estructura del repositorio

| Ruta                    | Contenido                                                                                                        |
| ----------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `app/`                  | App Router de Next.js: páginas, metadatos, login, documentación protegida y APIs.                                |
| `src/`                  | Componentes, hooks, servicios y catálogos i18n por funcionalidad. `src/core/` no usa React ni HTTP.              |
| `server/`               | Pool de PostgreSQL, esquema y migraciones, autenticación, control de acceso, logs, FinOps, administración y CLI. |
| `server/modules/azure/` | Lector de blobs, normalizadores, consultas, repositorios y datos de semilla.                                     |
| `functions/`            | Colector independiente con Azure Functions en Node.js.                                                           |
| `iac/`                  | Bicep y PowerShell para el despliegue en Azure.                                                                  |
| `docs/`                 | Documentación de referencia y diagramas de arquitectura.                                                         |
| `site/`                 | Web estática del producto para GitHub Pages.                                                                     |
| `tests/`                | Pruebas unitarias, de integración con PostgreSQL y de navegador con Playwright.                                  |

## Notas de escalado

- La web nunca ejecuta colectores ni migraciones al arrancar y puede replicarse detrás de un balanceador.
- Las migraciones se ejecutan como un job previo al despliegue; el proceso web nunca ejecuta DDL.
- Los snapshots son globales. Lanzar jobs independientes por suscripción sustituiría el inventario visible por resultados parciales.
- Existe una API paginada (`GET /api/inventory/azure/<reportId>/?limit=100`) para vistas grandes; la interfaz actual aún usa el endpoint del snapshot completo.
