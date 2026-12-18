# Proyectos del catálogo

Cada tablero del catálogo vive en su propia carpeta independiente y se agrupa por área:

```text
proyectos/
├── indicadores-presidencia/
│   └── index.html
├── seguimiento-usos/
│   ├── index.html
│   └── comparador.html
└── costo-operacion/
    ├── index.html
    └── datos/
```

Convenciones:

- Cada proyecto usa `proyectos/<slug>/index.html` como entrada.
- El catálogo raíz (`../index.html`) es el único punto central de acceso y organiza los tableros en **Presidencia**, **Demanda** y **Operaciones**.
- Cada tablero incluye un botón para volver al catálogo.
- Las fechas de **última actualización** se gestionan de forma independiente por tarjeta.
- Los tableros que aún viven en otros repositorios se enlazan por URL hasta que se migren; no se copian carpetas de proyectos externos en este repositorio.
