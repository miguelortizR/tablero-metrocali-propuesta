# Catálogo de Reportes — Oficina de Evaluación

Catálogo institucional de la **Dirección de Operaciones / Oficina de Evaluación** de Metro Cali S.A. Agrupa los tableros por área (**Presidencia**, **Demanda** y **Operaciones**) y cada proyecto vive en su propia carpeta bajo `proyectos/`.

## URLs publicadas

- **Catálogo de Reportes:** https://miguelortizr.github.io/tablero-metrocali-propuesta/
- **Indicadores Presidencia:** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/indicadores-presidencia/
- **Seguimiento de usos (diario):** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/seguimiento-usos/
- **Seguimiento de usos (comparar días):** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/seguimiento-usos/comparador.html
- **Costo de Operación:** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/costo-operacion/

## Estructura multiproyecto

```text
index.html                                    # Catálogo de Reportes por áreas
proyectos/
  indicadores-presidencia/index.html          # Presidencia · Indicadores Presidencia
  seguimiento-usos/
    index.html                                # Demanda · Seguimiento diario
    comparador.html                           # Demanda · Comparar días y promedios
    README.md
  costo-operacion/
    index.html                                # Operaciones · Costo de Operación
    README.md
    datos/costo_ruta_hora_<año>.csv.gz        # Detalle diario para exportación CSV
  README.md                                   # convenciones de carpetas
```

## Convenciones del portal

- **Tema claro por defecto** en el catálogo y en todos los tableros; el usuario puede cambiar a oscuro y la preferencia se guarda en el navegador (`localStorage`).
- **Encabezado común** en los tableros activos: franja azul superior, logo `M`, título y subtítulo propios, y botones de icono para **Volver al catálogo**, **Imprimir**, **Ayuda y mantenimiento** y **Tema**.
- Cada tablero incluye una **guía de ayuda y mantenimiento** en modal de dos columnas con medidas, fórmulas y contacto `maortiz@metrocali.gov.co`.
- **Costo de Operación** y **Seguimiento de usos** usan una barra lateral con tarjetas **Vistas** y **Filtros**, siguiendo el patrón del Tablero de Operaciones con el diseño claro/oscuro del portal.
- En **Indicadores Presidencia**, al usar **Profundizar**, el botón de retorno, la flecha del encabezado y el botón Atrás del navegador regresan a la vista principal de Presidencia (Batería y Metas); el catálogo solo se abre desde la vista principal.
- La tarjeta **Tablero de Operaciones** aparece como **En construcción** (martillo y borde punteado) y conserva el enlace externo a https://miguelortizr.github.io/salidas-operacion-sitm-mio/.
- Todo es HTML estático autocontenido: fuentes, logo, estilos y datos viajan dentro de los archivos, sin CDN ni recursos externos.
- La documentación completa de estructura, generación y publicación está en el repositorio fuente (`docs/PORTAL_TABLEROS.md`).

## Publicación

GitHub Pages: https://miguelortizr.github.io/tablero-metrocali-propuesta/
