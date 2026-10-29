# Colector de inventario

🇬🇧 [[English|Inventory Collector]]

El colector es un proyecto independiente de Azure Functions v4 en Node.js, en [`functions/`](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/functions/README.md). Recoge los recursos de Azure, construye el documento JSON completo que consume Goliat y lo publica en `cloud-inventory/azure/latest.json`. No necesita PostgreSQL ni importa código de Next.js.

## Cómo funciona una generación

El timer diario (02:00 UTC por defecto) y el endpoint HTTP autenticado guardan una operación y envían un mensaje a la cola. El worker:

1. Adquiere una lease compartida y renovable para que solo una generación publique a la vez.
2. Lee las suscripciones configuradas y consulta **Azure Resource Graph** con paginación.
3. Completa los datos desde **ARM**: pools de AKS, estado de las VM, redes y subredes, reglas de NSG, conexiones de private endpoints, runbooks y webhooks de Automation, webhooks de Container Registry y detalles de PostgreSQL/MySQL Flexible Server.
4. Construye 69 informes de origen, totales, agrupaciones y columnas de etiquetas.
5. Valida contrato, ámbito, recuentos, cobertura, IDs y tamaño, y publica con **condición ETag**.

Una consulta fallida aborta la generación y conserva el inventario anterior: Goliat nunca publica snapshots parciales.

Cada ejecución del worker tiene un límite de 14 minutos. La cola reintenta hasta cinco veces antes de marcar la operación como fallida. Los estados de las operaciones se conservan 30 días.

## Qué no se recoge

El colector solo lee la **configuración de los recursos**. No descarga contenido de blobs, datos de bases de datos, secretos de Key Vault, claves de cuentas ni cadenas de conexión, y solo publica las columnas permitidas por el contrato.

## Desplegar solo el colector

```powershell
.\functions\deploy.ps1 -ValidateOnly
.\functions\deploy.ps1 -SubscriptionId $subscriptionId -GrantReader -RunAfterDeploy
```

Opciones útiles:

```powershell
# Varias suscripciones del mismo tenant y etiquetas explícitas
.\functions\deploy.ps1 -SubscriptionId $subscriptionId `
  -InventorySubscriptionIds @($subscriptionId, '<otra-suscripción>') `
  -InventoryTagKeys @('Environment', 'Owner') -GrantReader

# Desactivar el timer y ejecutar bajo demanda
.\functions\deploy.ps1 -SubscriptionId $subscriptionId -DisableInventoryTimer

# Más memoria para inventarios grandes
.\functions\deploy.ps1 -SubscriptionId $subscriptionId -InstanceMemoryMB 2048
```

Para desplegar también la web y PostgreSQL, usa `.\goliat.ps1 deploy` (consulta [[Despliegue en Azure]]).

## API HTTP autenticada

| Método y ruta                                 | Uso                                       | Permiso              |
| --------------------------------------------- | ----------------------------------------- | -------------------- |
| `POST /api/inventory/generate`                | Solicitar una generación                  | `Inventory.Generate` |
| `GET /api/inventory/operations/{operationId}` | Estado, ETag y recuento de una operación  | `Inventory.Generate` |
| `GET /api/inventory/operations/current`       | Última operación o `idle`                 | `Inventory.Generate` |
| `POST /api/inventory/publish`                 | Validar y sustituir el documento completo | `Inventory.Publish`  |

Los handlers validan la firma RS256, emisor, tenant, audiencia, caducidad, cliente, tipo de token, scope y rol **antes de leer el cuerpo**. Si la API no está configurada, HTTP devuelve `503`, mientras el timer y el worker siguen funcionando. El despliegue completo configura la API automáticamente y solo concede `Inventory.Generate` a la identidad web.

Estados de una operación: `queued`, `running`, `retrying`, `succeeded`, `failed`.

## Desarrollo local

```powershell
Copy-Item .\functions\local.settings.example.json .\functions\local.settings.json
# Edita tenant, suscripciones y endpoint de Storage; usa AZURE_AUTH_MODE=default.
npm --prefix functions ci
npm --prefix functions run collect -- --output .\azure-inventory.local.json
npm --prefix functions run validate -- .\azure-inventory.local.json
```

`collect` usa tus credenciales locales de Azure y escribe un archivo local; no publica nada. Las pruebas no necesitan cuenta de Azure:

```bash
npm --prefix functions run check
npm --prefix functions test
node --test tests/function-contract.test.mjs
```

## Importar sin el botón Actualizar

```bash
npm run collect:azure
```

Importa el `azure/latest.json` actual directamente en PostgreSQL, sin solicitar una generación nueva.

Referencia completa: [functions/README.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/functions/README.md) y [docs/azure-function.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/azure-function.md).
