# Solución de problemas

🇬🇧 [[English|Troubleshooting]]

## Instalación local

**El panel falla con un error de TLS al conectar con PostgreSQL.**
En un servidor local sin TLS, configura `DB_SSL=false`. Con `DB_SSL=true` se verifican el certificado y el nombre de host; indica en `DB_SSL_CA_PATH` un archivo PEM si el servidor usa una CA privada.

**Tailwind o Next.js fallan con un error de binario nativo.**
Las dependencias se instalaron en otro sistema operativo. Vuelve a ejecutar `npm ci` en el sistema donde se ejecuta Next.js.

**El login bloquea el acceso en lugar de mostrar el panel.**
La configuración de autenticación está incompleta o es inválida. Revisa `DASHBOARD_AUTH_MODE`, `AUTH_SECRET` (al menos 32 bytes) y `AUTH_URL`. Goliat nunca pasa a acceso público.

**He cambiado el puerto y el login redirige a otra dirección.**
Actualiza `AUTH_URL` y `SITE_URL` junto con `PORT`.

**`npm run db:seed` se niega a ejecutarse.**
Está deshabilitado con `NODE_ENV=production`.

## Actualización e inventario

**Actualizar devuelve `409 refresh_busy`.**
Otro usuario o réplica ya está actualizando. Solo se ejecuta una actualización manual a la vez; espera a que termine.

**La API HTTP de la Function devuelve `503`.**
La API de Entra de la Function no está configurada. Ejecuta `.\iac\configure-refresh.ps1`. Mientras tanto, el timer y el worker siguen funcionando.

**La primera generación tras el despliegue falla.**
Las asignaciones de Azure RBAC pueden tardar varios minutos en propagarse. Comprueba que la identidad de la Function tiene **Reader** en las suscripciones (`-GrantReader`) y solicita otra generación.

**El panel sigue mostrando datos antiguos después de ejecutarse el timer.**
El timer publica el blob, pero no lo importa. Pulsa **Actualizar** o ejecuta `npm run collect:azure`. Administración avisa cuando el inventario publicado y el importado son distintos.

**Los inventarios grandes fallan o agotan el tiempo.**
Aumenta la memoria de la Function con `-InstanceMemoryMB 2048`, `INVENTORY_REFRESH_TIMEOUT_MS` (máximo 900000) y, si hace falta, `AZURE_MAX_OBJECT_MB`.

**No aparecen las nuevas columnas de etiquetas.**
Después de guardar las etiquetas en Administración, actualiza el inventario para que el colector regenere las columnas.

## Acceso

**Administración no aparece para un nuevo administrador.**
El usuario debe cerrar sesión y volver a entrar después de ser añadido, para que la sesión incluya `oid` y `tid`. Comprueba que se ha configurado el **ID de objeto** (no el correo). Administración requiere login con Entra ID.

**La vista Miembros falla justo después de `.\goliat.ps1 members`.**
El consentimiento de Graph y el token de la identidad administrada pueden tardar en propagarse. Un administrador de Entra debe consentir `User.Read.All`; ser propietario de la suscripción no basta.

**El script de Miembros se detiene con `appRoleAssignmentRequired=true`.**
La vista Miembros lista todas las cuentas del tenant y no admite aplicaciones que exigen asignación individual de usuarios. En ese caso mantén `DASHBOARD_MEMBERS_ENABLED=false`.

## FinOps

**FinOps devuelve `429`.**
Cada proceso admite dos consultas de costes simultáneas. Espera el intervalo indicado en `Retry-After`.

**Una suscripción aparece como no disponible.**
La identidad web necesita **Cost Management Reader** en ella. Los contratos EA, MCA o CSP pueden requerir acceso de facturación adicional.

## Despliegue en Azure

**PowerShell no permite ejecutar los scripts.**
Ejecuta `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`. Solo afecta a la sesión actual.

**No se encuentra `az`.**
Indica su ruta con `-AzPath 'C:\ruta\az.cmd'`.

**La web se suspende o va lenta en F1.**
F1 tiene 60 minutos de CPU al día y arranques en frío. Vuelve a desplegar con `-WebSku B1`.

**PostgreSQL se ha iniciado solo.**
Azure reinicia automáticamente un Flexible Server detenido tras siete días.

**El despliegue rechaza un grupo de recursos existente.**
El grupo no tiene las etiquetas de propiedad de Goliat. Usa otro `-Name` en lugar de apropiarte de un grupo que pertenece a otra cosa.

¿Sigues bloqueado? Abre una [issue](https://github.com/danieljsaldana/goliat-cloud-inventory/issues) con los pasos, el error y el `requestId` correspondiente de los logs. No incluyas nunca secretos ni tokens.
