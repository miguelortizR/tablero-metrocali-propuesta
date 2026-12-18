# Catálogo de Tableros — Oficina de Evaluación

Catálogo y presentación institucional de la **Dirección de Operaciones / Oficina de Evaluación** de Metro Cali S.A., separado del tablero de Gerencia.

## Estructura multiproyecto

```text
index.html                                  # catálogo de tableros
proyectos/
  indicadores-gerencia/
    index.html                              # tablero Indicadores Gerencia
  README.md                                 # convenciones de carpetas
tablero-gerencia.html                       # redirección a la ruta anterior
```

Cada proyecto futuro tendrá su propia carpeta bajo `proyectos/<slug>/index.html`. El catálogo centraliza los accesos y cada tablero incluye un botón para volver al catálogo.

## Publicación

GitHub Pages: https://miguelortizr.github.io/tablero-metrocali-propuesta/

Todo es HTML estático autocontenido: fuentes, logo, estilos y datos viajan dentro de los archivos.
