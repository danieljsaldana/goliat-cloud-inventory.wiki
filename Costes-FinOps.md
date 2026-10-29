# Costes FinOps

🇬🇧 [[English|FinOps]]

La sección FinOps (`/es/finops/`, `/en/finops/`) muestra **costes reales o amortizados** de Azure Cost Management. Los datos se consultan a Azure bajo demanda; Goliat no guarda un libro de gastos propio.

## Qué muestra

- Selector de los últimos doce meses (UTC), coste real o amortizado antes de impuestos.
- Filtros de suscripción y moneda. **Nunca se mezclan monedas.**
- Gasto total, evolución diaria y distribución por recurso, servicio, suscripción o grupo de recursos.
- Gráfico de tarta con los cinco recursos principales y el resto, con importes y porcentajes.
- Detalle paginado y con búsqueda por recurso y servicio. Los recursos existentes enlazan al inventario; los eliminados y los cargos sin recurso conservan sus importes.
- Estados explícitos de carga, sin datos, errores de acceso, limitación de consultas y resultados parciales. Los días sin datos aparecen como huecos, nunca como cero.

## Configuración

```dotenv
FINOPS_AUTH_MODE=default            # default | client-secret | managed-identity
FINOPS_SUBSCRIPTION_IDS=            # hasta 20; vacío reutiliza el catálogo del inventario
```

- En local, `default` usa `DefaultAzureCredential`, que puede aprovechar tu sesión de `az login`.
- En Azure se usa la identidad administrada de la web. El despliegue asigna **Cost Management Reader** en cada suscripción del inventario.
- Los contratos EA, MCA o CSP pueden requerir acceso de facturación adicional. Consulta [los permisos de Cost Management](https://learn.microsoft.com/es-es/azure/cost-management-billing/costs/assign-access-acm-data).

## Límites

- Caché privada por proceso de hasta 10 minutos; los resultados parciales se conservan 30 segundos.
- Como máximo dos consultas simultáneas por proceso, con cuatro suscripciones en paralelo cada una. El exceso devuelve `429` con `Retry-After: 5`.
- Los resultados se limitan a 50 000 filas y 8 MiB, y la caché a 16 MiB. Las suscripciones que superan el límite aparecen como no disponibles, nunca con coste cero.
- Los importes del mes en curso son estimados y Azure puede revisarlos.

No se implementan presupuestos, previsiones, recomendaciones de ahorro ni reparto de costes por etiquetas actuales.

Referencia completa: [docs/finops.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/finops.md).
