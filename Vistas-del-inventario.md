# Vistas del inventario

🇬🇧 [[English|Inventory Views]]

El panel ofrece **73 vistas en 12 grupos**. Cada categoría tiene un **Resumen** con KPIs, gráficas interactivas y recursos únicos. Todas las tablas de detalle permiten filtrar por suscripción, buscar, filtrar columnas, agrupar, ordenar, paginar y exportar.

| Grupo                           | Servicios y vistas                                                                                                                                                                                                                                    |
| ------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inventario                      | Suscripciones, todos los recursos, grupos de recursos, distribución por tipo y totales                                                                                                                                                                |
| Cómputo                         | Máquinas virtuales, resumen de VMs, VM Scale Sets y Azure Arc                                                                                                                                                                                         |
| Contenedores                    | AKS, node pools, Container Registry y Container Apps                                                                                                                                                                                                  |
| Web, Functions y APIs           | Web Apps, App Service Plans, Azure Functions y API Management                                                                                                                                                                                         |
| Red                             | VNets, subredes, private endpoints, NSG y reglas, servicios de red, DNS, tablas de rutas, IP públicas, balanceadores, Application Gateway, Azure Firewall y políticas, Front Door y CDN, VPN y ExpressRoute, NAT Gateway, Bastion e interfaces de red |
| Almacenamiento y backup         | Storage Accounts, discos administrados y almacenes de backup                                                                                                                                                                                          |
| Bases de datos                  | Resumen de bases de datos, PostgreSQL, MySQL, SQL Server y bases SQL, Cosmos DB, Redis y Managed Redis                                                                                                                                                |
| Seguridad e identidades         | Key Vault, inquilinos externos e identidades administradas asignadas por el usuario                                                                                                                                                                   |
| Integración y automatización    | Logic Apps, API Connections, Service Bus, Event Hubs, Event Grid, cuentas de Automation, runbooks y webhooks                                                                                                                                          |
| Datos e inteligencia artificial | Servicios de IA, Azure OpenAI, Machine Learning, AI Search, Data Factory, Synapse y Databricks                                                                                                                                                        |
| Observabilidad                  | Recursos de monitorización, Log Analytics, Application Insights y dashboards compartidos                                                                                                                                                              |
| Etiquetas                       | Cobertura, catálogo de claves, recursos por etiqueta y agrupaciones globales y por suscripción                                                                                                                                                        |

## Rutas

Las páginas usan nombres semánticos en ambos idiomas, por ejemplo `/es/inventario/functions/` o `/en/inventario/postgresql/`. El mismo identificador se usa en el catálogo, el contrato JSON, PostgreSQL y la API (`/api/inventory/azure/functions/`).

## Búsqueda global

Pulsa `Ctrl+K` / `⌘K` para buscar recursos por nombre, ID, etiqueta o suscripción, además de suscripciones y vistas. La búsqueda trabaja sobre el inventario cargado, sin llamadas adicionales a la nube.

## Etiquetas

Las etiquetas seleccionadas en [[Administración]] se convierten en columnas de las vistas. El modo automático detecta todas las etiquetas; una lista explícita limita las columnas pero conserva todas las etiquetas originales en `tags_json`. Después de guardar, actualiza el inventario para regenerar las columnas.

## Añadir o cambiar columnas

1. Edita el catálogo en [`src/core/inventory/reports/`](https://github.com/danieljsaldana/goliat-cloud-inventory/tree/main/src/core/inventory/reports).
2. Ejecuta `npm run inventory:sync` y actualiza el mapeo de propiedades del colector.
3. Ejecuta `npm test` y `npm run test:functions`.
4. Despliega la Function y la web con el mismo contrato y pulsa **Actualizar**.

Referencia completa: [docs/azure-services.md](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/docs/azure-services.md).
