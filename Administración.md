# Administración

🇬🇧 [[English|Administration]]

La sección Administración (`/es/admin/`, `/en/admin/`) está disponible para los administradores de Goliat que inician sesión con Microsoft Entra ID. El modo demo no tiene Administración. Consulta [[Autenticación y roles]] para conceder acceso.

Puedes probar una versión simulada con datos ficticios en la [demo de la web](https://danieljsaldana.github.io/goliat-cloud-inventory/).

## Qué muestra

- **Azure Function:** estado, región, runtime, memoria y límite de instancias, con gráficas de ejecuciones, memoria y CPU.
- **Programación del inventario:** activar o pausar el timer, a diario a una hora UTC o cada 1, 2, 3, 4, 6, 8 o 12 horas.
- **Estado del inventario:** fecha del inventario importado, vistas, errores y la última generación solicitada por HTTP. Aparece un aviso cuando el blob publicado difiere del snapshot importado.
- **Etiquetas a monitorizar:** búsqueda, selección de claves o detección automática.
- **PostgreSQL:** comprobación de conexión, base de datos, servidor, versión, TLS, tamaño, vistas y filas importadas, además de gráficas de CPU/memoria, conexiones y disco.
- **Blob Storage:** accesibilidad del archivo, contenedor, ruta, endpoint, tamaño, nivel de acceso, cifrado y última modificación, además de gráficas de solicitudes, tráfico y latencia.

Las gráficas usan muestras horarias de **1, 6, 12, 24 o 48 horas, o 7 días** (UTC). Los contadores y el tráfico se suman; los porcentajes, conexiones, disco y latencia se promedian. Las muestras ausentes se muestran como huecos, nunca como cero.

**Consultar Azure** vuelve a leer métricas, configuración, PostgreSQL y propiedades del blob. No genera un inventario; para eso usa **Actualizar** en el panel.

## Permisos

La identidad web recibe dos roles personalizados con permisos mínimos: uno limitado a gestionar la Function colectora y `Goliat Data Metrics Reader` (solo `Microsoft.Insights/metrics/read`) sobre PostgreSQL y Storage. No puede cambiar la configuración ni leer datos de esos recursos. Nunca se devuelven contraseñas, usuarios de conexión, cadenas de conexión ni tokens.

## Notas

- Las métricas proceden de Azure Monitor y pueden llegar con retraso. Las ejecuciones incluyen llamadas HTTP, consultas de estado y el timer; no equivalen al número de inventarios generados.
- Las métricas de PostgreSQL corresponden a todo el servidor; las de Blob, a todos los contenedores de la cuenta.
- Para conservar los cambios de programación al volver a desplegar la infraestructura, actualiza `inventory.schedule` e `inventory.disableTimer` en el archivo privado del proyecto.
- Con PostgreSQL externo, deja vacío `AZURE_POSTGRES_RESOURCE_ID`: los detalles SQL siguen funcionando, sin las gráficas de Azure.

Referencia completa: [docs/administration.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/administration.md).
