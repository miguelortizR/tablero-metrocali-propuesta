# Proyectos del catálogo

Cada tablero del catálogo vive en su propia carpeta independiente:

```text
proyectos/
├── indicadores-gerencia/
│   └── index.html
├── seguimiento-usos/
│   └── index.html
├── costo-operacion/
│   └── index.html
├── tablero-general/       # cuando se integre a este repositorio
├── operaciones/           # cuando se integre a este repositorio
└── demanda/               # cuando esté disponible
```

Convenciones:

- Cada proyecto usa `proyectos/<slug>/index.html` como entrada.
- El catálogo raíz (`../index.html`) es el único punto central de acceso.
- Cada tablero incluye un botón para volver al catálogo.
- Las fechas de **última actualización** se gestionan de forma independiente por tarjeta.
- Los proyectos que aún viven en otros repositorios se enlazan por URL hasta que se migren.
