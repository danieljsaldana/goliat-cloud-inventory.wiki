# Autenticación y roles

🇬🇧 [[English|Authentication and Roles]]

Con `DASHBOARD_AUTH_ENABLED=true` (por defecto), todas las páginas y APIs de datos exigen sesión. Una configuración incompleta o inválida **bloquea el acceso**; Goliat nunca pasa a modo público.

## Modos de inicio de sesión

### Modo demo

```dotenv
DASHBOARD_AUTH_MODE=demo
DASHBOARD_USERNAME=<usuario>
DASHBOARD_PASSWORD=<contraseña>
AUTH_SECRET=<32+ bytes aleatorios>
```

Un único usuario y contraseña, con una pantalla de login que funciona también sin JavaScript. Útil para desarrollo local y evaluación. El modo demo no incluye Administración ni Miembros.

### Microsoft Entra ID

```dotenv
DASHBOARD_AUTH_MODE=azure-ad
AUTH_MICROSOFT_ENTRA_ID_ID=<ID de cliente de la aplicación>
AUTH_MICROSOFT_ENTRA_ID_SECRET=<secreto de cliente>
AUTH_MICROSOFT_ENTRA_ID_ISSUER=https://login.microsoftonline.com/<tenant-id>/v2.0
```

1. Registra una aplicación **web** en Microsoft Entra ID.
2. Añade la URI de redirección `<AUTH_URL>/api/auth/callback/microsoft-entra-id`.
3. Configura las variables anteriores. Solo se acepta ese tenant (un único tenant, PKCE, Auth.js).

Al desplegar con `.\goliat.ps1 deploy -AuthMode tenant`, la aplicación y su callback se crean automáticamente. Consulta [[Despliegue en Azure]].

La foto del usuario se obtiene una vez al iniciar sesión desde Microsoft Graph con el permiso delegado `User.Read` y se guarda como miniatura de 48×48 en la sesión.

## Sesiones

- Cookies JWT `HttpOnly` y `SameSite=Lax`, válidas durante 8 horas.
- `AUTH_SECRET` debe tener al menos 32 bytes aleatorios y ser idéntico en todas las réplicas.
- Cambiar el modo de inicio de sesión invalida las sesiones existentes.
- Las credenciales del panel son independientes de las identidades que usa el colector.

## Roles de Goliat

| Rol           | Acceso                                                                            |
| ------------- | --------------------------------------------------------------------------------- |
| Miembro       | Inventario de Azure, FinOps y arquitectura.                                       |
| Administrador | Todo lo anterior, más [[Administración]], programación del inventario y Miembros. |

Estos roles **no son roles de Azure RBAC ni roles de directorio de Entra**. Goliat nunca modifica usuarios, contraseñas, grupos, licencias ni asignaciones de roles del directorio.

### Administradores iniciales

Los administradores iniciales se identifican por su **ID de objeto** en el tenant del panel, nunca por nombre o correo:

```powershell
.\iac\configure-administration.ps1 -ObjectIds '<id-de-objeto-del-usuario>'
```

En local, configura `DASHBOARD_ADMIN_OBJECT_IDS`. La lista se evalúa en cada petición. La primera vez que se habilita la administración, el usuario debe **cerrar sesión y volver a entrar** para que la sesión incluya `oid` y `tid`. Los administradores iniciales son la vía de recuperación: no se pueden revocar desde la interfaz.

### Vista Miembros

La vista opcional Miembros permite a los administradores buscar cuentas del tenant y conceder o retirar el rol de administrador de Goliat, con confirmación y registro de auditoría en PostgreSQL.

```powershell
.\goliat.ps1 members
# Sin conectividad directa a PostgreSQL desde tu equipo:
.\goliat.ps1 members -DatabaseFromWeb
```

El comando concede **únicamente** el permiso de aplicación `User.Read.All` de Microsoft Graph a la identidad administrada de la web. Debe dar su consentimiento un administrador de Entra autorizado; ser propietario de la suscripción no basta. Se detiene si la aplicación exige asignación de usuarios (`appRoleAssignmentRequired=true`).

Reglas que aplica el servidor:

- Un administrador no puede cambiar su propio rol, y los administradores iniciales protegidos no se pueden modificar.
- Las cuentas deshabilitadas no pueden recibir nuevas concesiones.
- El rol se vuelve a comprobar en el servidor en cada petición; una sesión antigua no conserva derechos revocados.
- Los cambios simultáneos se serializan. Una lista desactualizada devuelve `409 role_conflict` sin sobrescribir otro cambio.

Referencia completa: [docs/members.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/members.md) y [docs/administration.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/administration.md).
