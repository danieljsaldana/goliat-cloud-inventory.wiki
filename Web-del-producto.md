# Web del producto

🇬🇧 [[English|Product Website]]

La web del producto se publica con GitHub Pages en <https://danieljsaldana.github.io/goliat-cloud-inventory/>. Es una página estática bilingüe (español e inglés) que comparte los colores, las fuentes y los patrones visuales del panel.

## Demo interactiva

La demo funciona **por completo en el navegador con datos ficticios**. Nunca se conecta a Azure, Microsoft Graph ni PostgreSQL, y todos los cambios se pierden al recargar.

| Pestaña    | Qué puedes probar                                                                                                                                         |
| ---------- | --------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Inventario | 214 recursos ficticios en cinco suscripciones, con categorías, filtro de suscripción, búsqueda, etiquetas, paginación y detalles.                         |
| FinOps     | Una simulación determinista de costes de tres meses. No son datos de facturación.                                                                         |
| Usuarios   | Seis cuentas ficticias, filtros por rol y confirmación de cambios del rol de administrador.                                                               |
| Admin      | Métricas de Function, PostgreSQL y Storage, programación, etiquetas a monitorizar y escenarios como servicios no disponibles o una importación pendiente. |

La demo usa la misma semilla de inventario que `npm run db:seed` y reutiliza las categorías, traducciones, paginación y reglas de validación del producto.

La sección de arquitectura incluye los dos diagramas de Archify, el flujo de la aplicación y el despliegue en Azure, con un selector para cambiar entre ellos.

## Compilar en local

```bash
npm run build:site   # prepara los recursos generados en site/assets
npm run test:site    # compila y ejecuta las pruebas de navegador de la web
```

`build:site` copia los diagramas, la imagen para redes sociales y utilidades compartidas del producto, y genera los datos ficticios de la demo. No necesita credenciales ni acceso a la red. Los recursos generados están ignorados por Git.

## Despliegue

El workflow [`pages.yml`](https://github.com/danieljsaldana/goliat-cloud-inventory/blob/main/.github/workflows/pages.yml) compila la web y la despliega en el entorno `github-pages`. Se ejecuta con los push a `main` que modifican la web o sus fuentes, o manualmente.

Para activarlo en un fork:

1. Ve a **Settings → Pages** y elige **GitHub Actions** como **Source**.
2. Haz push a `main` o ejecuta el workflow manualmente.

## Compartir en redes sociales

La página incluye metadatos Open Graph y de Twitter en el HTML inicial, con una imagen de portada de 1730 × 909, así que los enlaces muestran una tarjeta de vista previa sin JavaScript.
