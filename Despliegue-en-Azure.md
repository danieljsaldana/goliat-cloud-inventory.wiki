# Despliegue en Azure

🇬🇧 [[English|Deploying to Azure]]

Goliat incluye plantillas Bicep y scripts PowerShell que crean todo el entorno en **un único grupo de recursos** (`rg-goliat-dev` por defecto). Todo se opera desde la raíz del repositorio con `goliat.ps1`.

## Qué se crea

| Componente  | Configuración inicial                                                                              | Coste                                          |
| ----------- | -------------------------------------------------------------------------------------------------- | ---------------------------------------------- |
| Web         | App Service Linux **F1**, Node.js 24                                                               | Plan gratuito, sujeto a cuotas                 |
| PostgreSQL  | Flexible Server Burstable **B1ms**, 32 GB, sin alta disponibilidad, backups de 7 días              | Cómputo y almacenamiento de pago               |
| Function    | **Flex Consumption**, 512 MB, sin instancias permanentes, Node.js 22                               | Por ejecución, dentro de la franquicia mensual |
| Storage     | StorageV2 Standard LRS, contenedores privados, autenticación Entra ID                              | Almacenamiento y operaciones                   |
| Identidades | Identidades administradas con roles mínimos; registros Entra para el login y la API de la Function | —                                              |

**La solución completa no es gratuita.** PostgreSQL no escala a cero. F1 tiene 60 minutos de CPU al día, no tiene SLA y puede suspender la web al superar sus cuotas; usa `-WebSku B1` si necesitas más capacidad. No se crean ACR, máquinas virtuales, Log Analytics, Application Insights, redes privadas ni CDN.

## Requisitos

- PowerShell 5.1 o superior, o PowerShell 7.
- Azure CLI con Bicep.
- **Docker Desktop en modo Linux**, Node.js 22.12+ y npm (la web se compila en Linux antes de desplegarla).
- Permisos para crear recursos y asignar roles (`Owner`, o `Contributor` + `Role Based Access Control Administrator`).
- Para el login con Entra y la API de la Function: permisos para registrar aplicaciones y asignar app roles en el tenant. `Owner` de Azure por sí solo no los concede.

## Desplegar

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned   # solo si se bloquean los scripts
Copy-Item .\iac\.env.example .\iac\.env                            # después edita AZURE_SUBSCRIPTION_ID
az login --tenant '<TENANT_ID>' --use-device-code
az bicep install

.\goliat.ps1 init        # configuración privada local; no crea recursos en Azure
.\goliat.ps1 validate    # compila Bicep; no necesita login
.\goliat.ps1 plan        # previsualización what-if
.\goliat.ps1 deploy -GrantReader -RunAfterDeploy
```

- `-GrantReader` asigna **Reader** a la identidad de la Function en las suscripciones a inventariar.
- `-RunAfterDeploy` solicita una primera generación. No espera a que termine ni la importa; después usa **Actualizar** en el panel.

Elige el modo de login de forma explícita y usa el mismo en `plan` y `deploy`:

```powershell
.\goliat.ps1 deploy -AuthMode tenant -TenantId '<TENANT_ID>'   # Microsoft Entra ID
.\goliat.ps1 deploy -AuthMode demo                             # usuario y contraseña
```

Incluso con login demo, las llamadas web → Function usan una API de Entra autenticada.

## Comandos

| Comando                     | Qué hace                                                                                      |
| --------------------------- | --------------------------------------------------------------------------------------------- |
| `.\goliat.ps1 help`         | Muestra la ayuda; no necesita configuración ni login.                                         |
| `.\goliat.ps1 init`         | Prepara la configuración privada local.                                                       |
| `.\goliat.ps1 validate`     | Compila la plantilla Bicep sin acceder a la suscripción.                                      |
| `.\goliat.ps1 build`        | Compila la web en Docker Linux en `iac/.azure/<nombre>.web.zip`.                              |
| `.\goliat.ps1 plan`         | Previsualiza los cambios de infraestructura.                                                  |
| `.\goliat.ps1 deploy`       | Compila, crea o actualiza la infraestructura, inicializa PostgreSQL y publica web y Function. |
| `.\goliat.ps1 members`      | Activa la vista Miembros (consulta [[Autenticación y roles]]).                                |
| `.\goliat.ps1 stop`         | Detiene web, Function y PostgreSQL.                                                           |
| `.\goliat.ps1 start`        | Inicia PostgreSQL, Function y web.                                                            |
| `.\goliat.ps1 destroy-plan` | Muestra lo que borraría `destroy`.                                                            |
| `.\goliat.ps1 destroy`      | **Elimina el grupo de recursos completo y sus datos.**                                        |

Opciones habituales: `-Name <entorno>`, `-SubscriptionId <id>`, `-Location <región>` (por defecto `westeurope`), `-WebSku F1|B1`, `-AzPath <ruta de az>`.

## Configuración tras el despliegue

```powershell
.\iac\configure-administration.ps1 -ObjectIds '<id-de-objeto-del-usuario>'   # administradores de Goliat
.\iac\configure-refresh.ps1                                                  # repara solo la conexión de Actualizar
.\goliat.ps1 members                                                         # vista Miembros opcional
```

FinOps asigna automáticamente **Cost Management Reader** a la identidad web en las suscripciones del inventario. Administración usa dos roles personalizados con permisos mínimos, entre ellos `Goliat Data Metrics Reader` (solo `Microsoft.Insights/metrics/read`).

## Secretos y archivos locales

Los secretos se escriben solo en `iac/.env` e `iac/.azure/*.local.json`, ambos ignorados por Git. No los compartas. Las salidas en `iac/.azure/<nombre>.json` contienen endpoints e IDs, nunca claves ni tokens.

## Detener o destruir

- `stop` conserva los datos. Storage, el almacenamiento de PostgreSQL y sus backups siguen costando, y Azure reinicia un PostgreSQL detenido tras siete días.
- `destroy` elimina el grupo de recursos **sin confirmación adicional**. Usa antes `destroy-plan`, o `-Confirm` para una confirmación interactiva.
- Los registros de aplicaciones Entra, las definiciones de roles personalizados y las asignaciones Reader fuera del grupo **no** se eliminan. Revoca las asignaciones Reader antes de destruir la identidad.

Referencia completa: [iac/COMMANDS.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/iac/COMMANDS.md), [iac/PROJECT.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/iac/PROJECT.md) e [iac/README.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/iac/README.md).
