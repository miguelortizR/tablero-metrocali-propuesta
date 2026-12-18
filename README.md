# Catálogo de Tableros — Oficina de Evaluación

Catálogo y presentación institucional de la **Dirección de Operaciones / Oficina de Evaluación** de Metro Cali S.A., separado del tablero de Gerencia.

## Estructura multiproyecto

```text
index.html                                  # catálogo de tableros
proyectos/
  indicadores-gerencia/index.html           # Indicadores Gerencia
  seguimiento-usos/index.html               # Seguimiento de usos (Seguimiento diario)
  costo-operacion/index.html                # Costo de Operación
  README.md                                 # convenciones de carpetas
tablero-gerencia.html                       # redirección a la ruta anterior
```

Cada proyecto vive en su propia carpeta bajo `proyectos/<slug>/index.html`. El catálogo centraliza los accesos, cada tablero incluye un botón para volver al catálogo y cada tarjeta muestra su propia fecha de última actualización.

## Publicación

GitHub Pages: https://miguelortizr.github.io/tablero-metrocali-propuesta/

Todo es HTML estático autocontenido: fuentes, logo, estilos y datos viajan dentro de los archivos.
