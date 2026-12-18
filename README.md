# Catálogo de Reportes — Oficina de Evaluación

Catálogo institucional de la **Dirección de Operaciones / Oficina de Evaluación** de Metro Cali S.A., organizado por áreas.

## Estructura multiproyecto

```text
index.html                                    # catálogo de reportes por áreas
proyectos/
  indicadores-presidencia/index.html          # Presidencia · Indicadores Presidencia
  seguimiento-usos/index.html                 # Demanda · Seguimiento diario
  seguimiento-usos/comparador.html            # Demanda · Comparar días y promedios
  costo-operacion/index.html                  # Operaciones · Costo de Operación
  README.md                                   # convenciones de carpetas
```

El catálogo agrupa los reportes en **Presidencia**, **Demanda** y **Operaciones**. Cada proyecto vive en su propia carpeta bajo `proyectos/<slug>/index.html`. El catálogo centraliza los accesos, cada tablero incluye un botón para volver al catálogo y cada tarjeta muestra su propia fecha de última actualización. Todos los tableros inician en tema claro y permiten cambiar a oscuro conservando la preferencia en el navegador.

## Publicación

GitHub Pages: https://miguelortizr.github.io/tablero-metrocali-propuesta/

Todo es HTML estático autocontenido: fuentes, logo, estilos y datos viajan dentro de los archivos.
