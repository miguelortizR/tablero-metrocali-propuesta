# Informes Generales — Oficina de Evaluación

Portada y presentación institucional de la **Dirección de Operaciones / Oficina de Evaluación** de Metro Cali S.A., separada del tablero de Gerencia.

## Estructura multiproyecto

```text
index.html                                  # portada institucional
proyectos/
  indicadores-gerencia/
    index.html                              # tablero Indicadores Gerencia
  README.md                                 # convenciones de carpetas
tablero-gerencia.html                       # redirección a la ruta anterior
```

Cada proyecto futuro tendrá su propia carpeta bajo `proyectos/<slug>/index.html`. La portada enlaza a ellos y cada tablero incluye un botón para volver a la portada.

## Publicación

GitHub Pages: https://miguelortizr.github.io/tablero-metrocali-propuesta/

Todo es HTML estático autocontenido: fuentes, logo, estilos y datos viajan dentro de los archivos.
