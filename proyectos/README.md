# Proyectos del catálogo

Cada tablero registrado en el catálogo vive en su propia carpeta independiente y se agrupa por área:

```text
proyectos/
├── indicadores-presidencia/
│   └── index.html
├── velocidades-corredor/
│   └── index.html
├── tablero-operaciones/
│   └── index.html
├── seguimiento-usos/
│   ├── index.html
│   ├── comparador.html
│   └── README.md
├── prediccion-demanda/
│   └── index.html
├── costo-operacion/
│   ├── index.html
│   ├── README.md
│   └── datos/
│       └── costo_ruta_hora_<año>.csv.gz
└── indicadores-concesionarios/
    └── index.html
```

## Convenciones

- Cada proyecto usa `proyectos/<slug>/index.html` como entrada; si tiene páginas adicionales (por ejemplo `comparador.html`) viven en la misma carpeta y se navegan entre sí.
- El catálogo raíz (`../index.html`) es el único punto central de acceso y organiza los tableros en **Presidencia**, **Demanda** y **Operaciones**.
- Todos los tableros activos inician en **tema claro**, comparten el encabezado con franja azul, logo `M` y botones de icono (**Volver al catálogo**, **Imprimir**, **Ayuda y mantenimiento**, **Tema**), e incluyen guía de ayuda y mantenimiento con contacto `maortiz@metrocali.gov.co`.
- Los tableros con varias vistas o páginas usan una barra lateral con tarjetas **Vistas** y **Filtros** (patrón del Tablero de Operaciones). En las profundizaciones de Indicadores Presidencia se vuelve primero a la vista principal del tablero, no directamente al catálogo.
- Las fechas de **última actualización** se gestionan de forma independiente por tarjeta.
- El **Tablero de Operaciones** se ubica en el área **Presidencia** como tarjeta **En reestructuración** con borde punteado ámbar y botón **Abrir versión previa**; enlaza localmente a `proyectos/tablero-operaciones/` y conserva la versión previa migrada (snapshot de datos del 9 dic 2026).
- En el área **Operaciones**, **Costo de Operación** e **Indicadores Operadores** (envoltura Power BI) tienen carpeta propia; **Tablero de Operaciones** es un placeholder **En construcción** y **Velocidades** enlaza la app real en la red interna (`http://maortiz:8502`).
- Los tableros que aún viven en otros repositorios se enlazan por URL hasta que se migren; no se copian carpetas de proyectos externos en este repositorio.

La estructura obligatoria para nuevos tableros está documentada en `docs/PORTAL_TABLEROS.md` del repositorio fuente.
