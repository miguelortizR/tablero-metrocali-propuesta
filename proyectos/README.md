# Proyectos del catálogo

Cada tablero del catálogo vive en su propia carpeta independiente y se agrupa por área:

```text
proyectos/
├── indicadores-presidencia/
│   └── index.html
├── seguimiento-usos/
│   ├── index.html
│   ├── comparador.html
│   └── README.md
└── costo-operacion/
    ├── index.html
    ├── README.md
    └── datos/
        └── costo_ruta_hora_<año>.csv.gz
```

## Convenciones

- Cada proyecto usa `proyectos/<slug>/index.html` como entrada; si tiene páginas adicionales (por ejemplo `comparador.html`) viven en la misma carpeta y se navegan entre sí.
- El catálogo raíz (`../index.html`) es el único punto central de acceso y organiza los tableros en **Presidencia**, **Demanda** y **Operaciones**.
- Todos los tableros activos inician en **tema claro**, comparten el encabezado con franja azul, logo `M` y botones de icono (**Volver al catálogo**, **Imprimir**, **Ayuda y mantenimiento**, **Tema**), e incluyen guía de ayuda y mantenimiento con contacto `maortiz@metrocali.gov.co`.
- Los tableros con varias vistas o páginas usan una barra lateral con tarjetas **Vistas** y **Filtros** (patrón del Tablero de Operaciones). En las profundizaciones de Indicadores Presidencia se vuelve primero a la vista principal del tablero, no directamente al catálogo.
- Las fechas de **última actualización** se gestionan de forma independiente por tarjeta.
- El **Tablero de Operaciones** es un tablero externo: su tarjeta se muestra **En construcción** con martillo y borde punteado, conserva el enlace a https://miguelortizr.github.io/salidas-operacion-sitm-mio/ y no tiene carpeta en este repositorio.
- Los tableros que aún viven en otros repositorios se enlazan por URL hasta que se migren; no se copian carpetas de proyectos externos en este repositorio.

La estructura obligatoria para nuevos tableros está documentada en `docs/PORTAL_TABLEROS.md` del repositorio fuente.
