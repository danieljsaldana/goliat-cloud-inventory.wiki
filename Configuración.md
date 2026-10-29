# Configuración

🇬🇧 [[English|Configuration]]

Goliat lee su configuración de variables de entorno. Todas están documentadas en [.env.example](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/.env.example). En local, `server/start-next.mjs` carga `.env` antes de arrancar Next.js; en Azure, los scripts de despliegue configuran App Service y `.env` nunca se sube.

> No uses nunca el prefijo `NEXT_PUBLIC_` para credenciales: esos valores se incluyen en el código que recibe el navegador.

## Web

| Variable                       | Descripción                                                                                |
| ------------------------------ | ------------------------------------------------------------------------------------------ |
| `PORT`                         | Puerto HTTP de `dev` y `start` (por defecto `4000`).                                       |
| `SITE_URL`                     | URL pública base, usada en los metadatos.                                                  |
| `INVENTORY_REFRESH_TIMEOUT_MS` | Espera máxima de una actualización manual. Por defecto `120000`, máximo `900000`.          |
| `INVENTORY_TAG_KEYS`           | Etiquetas para la recogida local de la Function, separadas por comas. Vacío detecta todas. |

## Logs

| Variable           | Valores                     |
| ------------------ | --------------------------- |
| `LOG_ENABLED`      | `true` \| `false`           |
| `LOG_LEVEL`        | `info` \| `warn` \| `error` |
| `LOG_HTTP_ENABLED` | `true` \| `false`           |

Los logs son JSON en `stderr` (Pino). Cada resumen de API incluye ruta, estado, duración y un `requestId`, que también se devuelve en `X-Request-ID`. Nunca se registran cuerpos, cookies, tokens, query strings ni SQL.

## Autenticación

| Variable                                   | Descripción                                                                                      |
| ------------------------------------------ | ------------------------------------------------------------------------------------------------ |
| `DASHBOARD_AUTH_ENABLED`                   | `true` (por defecto) exige sesión en páginas y APIs de datos.                                    |
| `DASHBOARD_AUTH_MODE`                      | `demo` o `azure-ad`.                                                                             |
| `AUTH_SECRET`                              | Secreto de sesión, mínimo 32 bytes aleatorios. Común a todas las réplicas.                       |
| `AUTH_URL`                                 | Origen canónico, por ejemplo `http://127.0.0.1:4000`.                                            |
| `DASHBOARD_USERNAME`, `DASHBOARD_PASSWORD` | Credenciales del modo `demo`.                                                                    |
| `AUTH_MICROSOFT_ENTRA_ID_ID`               | ID de aplicación (cliente) de Entra para el modo `azure-ad`.                                     |
| `AUTH_MICROSOFT_ENTRA_ID_SECRET`           | Secreto de cliente de Entra.                                                                     |
| `AUTH_MICROSOFT_ENTRA_ID_ISSUER`           | `https://login.microsoftonline.com/<tenant-id>/v2.0`                                             |
| `DASHBOARD_ADMIN_OBJECT_IDS`               | IDs de objeto de los administradores iniciales de Goliat, separados por comas (solo `azure-ad`). |
| `DASHBOARD_MEMBERS_ENABLED`                | Activa la vista Miembros (solo `azure-ad`).                                                      |

Consulta [[Autenticación y roles]].

## PostgreSQL

| Variable                                                            | Descripción                                                                            |
| ------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`           | Conexión de la web y los colectores (DML).                                             |
| `DB_POOL_SIZE`                                                      | Tamaño del pool por proceso (por defecto `5`).                                         |
| `DB_QUERY_TIMEOUT_MS`                                               | Límite de cada consulta (por defecto `60000`).                                         |
| `DB_SSL`                                                            | `true` verifica certificado y nombre de host; `false` para servidores locales sin TLS. |
| `DB_SSL_CA_PATH`                                                    | Archivo PEM de una CA privada. Vacío usa las CA del sistema.                           |
| `DB_MIGRATION_HOST`, `DB_MIGRATION_USER`, `DB_MIGRATION_PASSWORD`   | Credenciales DDL opcionales del migrador; vacío reutiliza `DB_*`.                      |
| `DB_MIGRATION_LOCK_TIMEOUT_MS`, `DB_MIGRATION_STATEMENT_TIMEOUT_MS` | Límites de las migraciones (por defecto 5 s y 15 min).                                 |

Dimensiona las conexiones como `réplicas × (pool + 3) + colectores + migrador + margen`: cada proceso web añade hasta tres conexiones para las actualizaciones manuales.

## Azure Storage (origen del inventario)

| Variable                                                    | Descripción                                            |
| ----------------------------------------------------------- | ------------------------------------------------------ |
| `AZURE_AUTH_MODE`                                           | `default`, `client-secret` o `managed-identity`.       |
| `AZURE_TENANT_ID`, `AZURE_CLIENT_ID`, `AZURE_CLIENT_SECRET` | Service principal para el modo `client-secret`.        |
| `AZURE_STORAGE_ACCOUNT_URL`                                 | `https://<cuenta>.blob.core.windows.net`               |
| `AZURE_STORAGE_CONTAINER`                                   | Por defecto `cloud-inventory`.                         |
| `AZURE_STORAGE_BLOB`                                        | Por defecto `azure/latest.json`.                       |
| `AZURE_MAX_OBJECT_MB`                                       | Tamaño máximo del blob a descargar (por defecto `64`). |

La identidad solo necesita permiso de **lectura** de blobs.

## Azure Function y Administración

| Variable                     | Descripción                                                                         |
| ---------------------------- | ----------------------------------------------------------------------------------- |
| `AZURE_FUNCTION_BASE_URL`    | URL base de la Function colectora.                                                  |
| `AZURE_FUNCTION_SCOPE`       | `api://<api-client-id>/.default`; quien llama necesita el rol `Inventory.Generate`. |
| `AZURE_FUNCTION_RESOURCE_ID` | ID ARM de la Function, usado por Administración.                                    |
| `AZURE_POSTGRES_RESOURCE_ID` | ID ARM del servidor PostgreSQL para las gráficas (opcional con PostgreSQL externo). |
| `AZURE_STORAGE_RESOURCE_ID`  | ID ARM de la cuenta de Storage para las gráficas.                                   |

## FinOps

| Variable                  | Descripción                                                                                  |
| ------------------------- | -------------------------------------------------------------------------------------------- |
| `FINOPS_AUTH_MODE`        | `default`, `client-secret` o `managed-identity`; si se omite reutiliza `AZURE_AUTH_MODE`.    |
| `FINOPS_SUBSCRIPTION_IDS` | Hasta 20 IDs de suscripción separados por comas. Vacío reutiliza el catálogo del inventario. |

Consulta [[Costes FinOps]].
