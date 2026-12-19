# Proyecto: Costo de Operación (`costo-operacion`)

Tablero HTML autocontenido que replica `Reportes_Bi\Costo_Operación.pbix` a partir de la base centralizada `data/base_datos.duckdb` (solo lectura).

## Fuentes DuckDB

- `fact_km_ejecutados` (`EJECUTADO_REAL` y `PROGRAMACION_PSO`)
- `dim_tarifas` (vigencias `inicio..fin` por `concesionario` y `tipología`)
- `fact_usos` (`uso_pago + integracion`)
- `dim_calendario` (`dia_tipo`)

## Contenido del tablero

- **Encabezado unificado:** franja azul superior, logo `M`, título `Costo de Operación`, subtítulo `Operaciones · generado <fecha>` y botones de icono **Volver al catálogo**, **Imprimir**, **Ayuda y mantenimiento** y **Tema**.
- **Tema claro por defecto** con alternancia a oscuro; la preferencia se guarda en `localStorage` (`mio-tema`).
- **Panel lateral de Vistas:** **General Costo Km** y **Costo vs Demanda y Tarifas** en una barra lateral con tarjetas **Vistas** y **Filtros**, siguiendo el patrón del Tablero de Operaciones pero con el diseño claro/oscuro del portal.
- **Filtros (panel lateral):** año, mes desde/hasta, concesionario (múltiple), tipología (múltiple) y tipo de día (múltiple), con botón **Limpiar filtros**. El botón **Exportar CSV ruta/hora** queda en la cabecera de la página.
- **General Costo Km:**
  - KPIs: Costo Km Ejecutado, Costo Km Programado (PSO), Kilómetros Ejecutados, Demanda Total e IPK.
  - Comparación multianual del costo ejecutado 2024–2026.
  - Costo ejecutado vs costo programado PSO por mes.
  - Costo por concesionario y por tipología de vehículo.
  - Top 15 líneas por costo ejecutado.
- **Costo vs Demanda y Tarifas:**
  - Costo ejecutado vs demanda total mensual.
  - IPK mensual (pasajeros por kilómetro).
  - Costo por tipo de día (Hábil / Sábado / Festivo).
  - Tabla de tarifas vigentes (`dim_tarifas`) con búsqueda por concesionario o tipología.
- **Exportación CSV ruta/hora:** el botón **Exportar CSV ruta/hora** descarga el detalle diario de `datos/costo_ruta_hora_<año>.csv.gz` y, cuando el navegador soporta `DecompressionStream`, genera un CSV filtrado por año, meses, concesionario, tipología y tipo de día. En `file://` descarga el archivo comprimido.
- **Diseño:** gráficas SVG con curvas suavizadas, áreas y barras degradadas; tablas con encabezado fijo; tarjetas y KPIs con acentos de color; guía **¿Qué mide Costo de Operación?** en modal de dos columnas con fórmulas, fuentes y contacto `maortiz@metrocali.gov.co`.
- **Pie:** fuentes DuckDB, mantenimiento y actualización con enlace de contacto.

## Generación

```powershell
uv run python proyectos/costo-operacion/tablero.py
```

Genera `proyectos/costo-operacion/index.html` y `proyectos/costo-operacion/datos/costo_ruta_hora_<año>.csv.gz`. El resultado se copia al portal con `scripts/preparar_portal.py` (`make portal`) y se enlaza desde el **Catálogo de Reportes** en el área **Operaciones**.

## Pruebas

- `tests/test_costo_operacion.py`: cálculo de costos, cruce con tarifas (incluidas tarifas nulas), IPK, HTML autocontenido y exportación CSV diaria por ruta y hora.
- `tests/test_portal.py`: copia del tablero y de `datos/` al portal.

**Autor:** Ing. Miguel Angel Ortiz Roldan
