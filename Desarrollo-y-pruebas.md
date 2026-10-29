# Desarrollo y pruebas

🇬🇧 [[English|Development and Testing]]

## Convenciones

- Solo JavaScript/JSX. Los contratos compartidos se documentan con JSDoc en archivos `types.js`.
- Un componente por carpeta (`index.jsx`). Los hooks gestionan estado, cancelación y recarga; los servicios de `api/` hacen las peticiones; `src/core/` no usa React ni HTTP.
- La interfaz usa **shadcn/ui** (New York, Radix UI) en `src/components/ui/primitives/`, Tailwind CSS 4 y Recharts 3 mediante `ChartContainer`. Añade controles con `npx shadcn@latest add <componente>` y adáptalos a la estructura de carpetas y a i18n.
- Todos los textos visibles tienen versión en español e inglés. Los identificadores y valores de Azure se conservan tal cual.
- `npm run lint` aplica las reglas de hooks y los límites entre capas, y rechaza `let`, ternarios anidados y cadenas de promesas.

## Pruebas

```bash
npm test                 # pruebas unitarias
npm run test:functions   # pruebas del colector
npm run lint && npm run format:check && npm run build
```

### Integración con PostgreSQL

```bash
RUN_DB_TESTS=1 npm test
```

Necesitan una base de datos temporal cuyo nombre termine en `_test`. Cubren migraciones repetibles, publicación de las 73 vistas, semilla repetible, rollback y deduplicación.

### Pruebas de navegador

```bash
npx playwright install chromium
npm run test:e2e
```

Compilan y arrancan el servidor de producción en el puerto 4100 con su propia sesión demo, un esquema aleatorio y datos ficticios. Cubren navegación, cambio de idioma, filtros, gráficas, el bloqueo de actualización con dos usuarios, FinOps, Administración y la vista de arquitectura, en escritorio y móvil.

### Pruebas de la web del producto

```bash
npm run test:site
```

Compila la web estática y ejecuta sus pruebas de navegador. Consulta [[Web del producto]].

Las pruebas simulan los SDK de la nube y nunca hacen un login real con Entra ID.

## Integración continua

[`dashboard-check.yml`](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/.github/workflows/dashboard-check.yml) se ejecuta en cada push y pull request: pruebas del colector en Node 22, y pruebas unitarias, de PostgreSQL 17 y de navegador en Node 24. No necesita secretos.

## Regenerar recursos

| Comando                      | Resultado                                                  |
| ---------------------------- | ---------------------------------------------------------- |
| `npm run docs:diagram`       | `docs/architecture.html` y `docs/azure-deployment.html`    |
| `npm run assets:brand`       | Logo, favicon, icono de Apple e imagen para redes sociales |
| `npm run docs:azure-example` | Ejemplo vacío del documento de inventario                  |
| `npm run inventory:sync`     | Sincroniza el contrato del inventario con el colector      |

## Contribuir

1. Haz un fork del repositorio y crea una rama.
2. Mantén los cambios acotados y añade pruebas para el comportamiento nuevo.
3. Ejecuta lint, la comprobación de formato y las pruebas relevantes.
4. Abre una pull request describiendo el cambio.

Comunica los problemas de seguridad de forma privada, como se explica en [[Seguridad]].
