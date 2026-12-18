# Proyecto: Seguimiento de usos (`seguimiento-usos`)

Primera hoja del proyecto `Proyecto_Seguimiento_usos` (**Seguimiento diario**), implementada como tablero HTML autocontenido a partir de la base centralizada `data/base_datos.duckdb` en modo solo lectura.

## Fuentes DuckDB

- `fact_usos`: usos pagos por fecha, hora y estación.
- `dim_estacion`: corredor de servicio y zona por estación.
- `dim_calendario`: tipo de día (`Hab`, `Sab`, `Fes`) y nombre del día.

## Contenido de la hoja

- Filtros por **corredor**, **zona**, **tipo de día** y **ruta / estación**.
- **Usos últimos 21 días**: barras horizontales por día, coloreadas por tipo de día.
- **Usos por hora**: curva del último día con datos frente al promedio de los 2 días de mayor demanda del mismo tipo de día de la semana anterior (horas 4–23).
- KPIs de total, promedio diario, último día y día pico.
- Descarga CSV de ambas gráficas y selector de tema claro/oscuro.
- Los corredores `Aerosuspendido` y `Sin Identificar` y la zona `Prueba` se excluyen igual que en la app original.

## Generación

```powershell
uv run python proyectos/seguimiento-usos/tablero.py
```

Genera `proyectos/seguimiento-usos/index.html`, listo para el Catálogo de Tableros. También se puede ejecutar con `make seguimiento-usos` y se copia al portal con `make portal`.

**Autor:** Ing. Miguel Angel Ortiz Roldan
