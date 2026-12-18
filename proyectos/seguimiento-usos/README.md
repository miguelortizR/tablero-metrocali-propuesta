# Proyecto: Seguimiento de usos (`seguimiento-usos`)

Primera hoja del proyecto `Proyecto_Seguimiento_usos` (**Seguimiento diario**), implementada como tablero HTML autocontenido a partir de la base centralizada `data/base_datos.duckdb` en modo solo lectura.

## Fuentes DuckDB

- `fact_usos`: usos pagos por fecha, hora y estación.
- `dim_estacion`: corredor de servicio y zona por estación.
- `dim_calendario`: tipo de día (`Hab`, `Sab`, `Fes`) y nombre del día.

## Contenido de la hoja

- Filtros por **corredor**, **zona**, **tipo de día** y **ruta / estación**.
- **Usos últimos 21 días**: barras horizontales por día, coloreadas por tipo de día; el filtro de tipo de día reduce las fechas mostradas.
- **Usos por hora**: curva del último día con datos frente al promedio de los 2 días de mayor demanda del mismo tipo de día de la semana anterior (horas 4–23). Con filtro de tipo de día usa el último día disponible de ese tipo frente a los 2 días más altos del mismo tipo en los últimos 21 días.
- **Comparar días y promedios**: permite agregar días específicos y promedios por periodo (desde/hasta, tipo de día y Top N) o usar accesos rápidos de últimos 7 días y semana anterior; incluye tabla comparativa con usos, hora pico y variación frente a la primera serie. El botón **Guardar** conserva la selección en `localStorage` de este navegador; no modifica ni publica cambios en GitHub. **Restablecer** vuelve a la selección por defecto y limpia lo guardado localmente.
- KPIs de total, promedio diario, último día y día pico.
- Descarga CSV de las gráficas y selector de tema claro/oscuro.
- Los corredores `Aerosuspendido` y `Sin Identificar` y la zona `Prueba` se excluyen igual que en la app original.

## Generación

```powershell
uv run python proyectos/seguimiento-usos/tablero.py
```

Genera `proyectos/seguimiento-usos/index.html`, listo para el Catálogo de Tableros. También se puede ejecutar con `make seguimiento-usos` y se copia al portal con `make portal`.

**Autor:** Ing. Miguel Angel Ortiz Roldan
