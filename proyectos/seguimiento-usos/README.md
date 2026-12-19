# Proyecto: Seguimiento de usos (`seguimiento-usos`)

Proyecto `Proyecto_Seguimiento_usos` implementado como tablero HTML autocontenido a partir de la base centralizada `data/base_datos.duckdb` en modo solo lectura. Incluye dos páginas independientes: **Seguimiento diario** y **Comparar días y promedios**.

## Fuentes DuckDB

- `fact_usos`: usos pagos por fecha, hora y estación.
- `dim_estacion`: corredor de servicio y zona por estación.
- `dim_calendario`: tipo de día (`Hab`, `Sab`, `Fes`) y nombre del día.

## Encabezado y diseño

- Encabezado unificado: franja azul superior, logo `M`, título `Seguimiento de usos`, subtítulo `Demanda · generado <fecha>` y botones de icono **Volver al catálogo**, **Imprimir**, **Ayuda y mantenimiento** y **Tema**.
- **Tema claro por defecto** con alternancia a oscuro; preferencia en `localStorage` (`seguimiento-usos-tema`).
- Guía **¿Qué mide Seguimiento de usos?** en modal de dos columnas, disponible en la página diaria y en el comparador, con medidas, filtros, exclusiones, fuentes y contacto `maortiz@metrocali.gov.co`.
- Página diaria a ancho completo (máximo 1840 px).

## Página 1 — Seguimiento diario (`index.html`)

- **Filtros:** corredor, zona, tipo de día y ruta/estación.
- **KPIs:** usos últimos 21 días, promedio diario, último día y día pico.
- **Usos por hora:** gráfica principal de la hoja a todo el ancho, ajustada para verse completa en la primera pantalla; curva horaria (horas 4–23) del último día con datos frente al promedio de los 2 días de mayor demanda del mismo tipo de día de la semana anterior. Con filtro de tipo de día usa el último día disponible de ese tipo frente a los 2 días más altos del mismo tipo en los últimos 21 días.
- **Usos últimos 21 días:** debajo de la curva como acordeón cerrado (**Ver gráfica**); al abrirlo muestra barras verticales compactas por día coloreadas por tipo de día, con fechas y tooltip. El filtro de tipo de día reduce las fechas mostradas.
- **Filtros laterales:** la tarjeta de filtros permanece siempre visible en ambas páginas; en el comparador contiene además el acordeón **Agregar días y promedios** (cerrado por defecto) y las series activas. Los párrafos introductorios bajo el título se retiraron para ganar espacio y mostrar antes las gráficas.
- **Enlaces de vistas versionados:** `index.html` y `comparador.html` se enlazan con `?v=<marca>` para evitar que el navegador muestre una versión anterior en caché.
- **CSV:** descarga de usos por día y por hora.
- **Ayuda:** botón de engranaje con la guía de medidas y mantenimiento.

## Página 2 — Comparar días y promedios (`comparador.html`)

- **Filtros:** corredor, zona y ruta/estación (el tipo de día se elige dentro de cada promedio).
- **Comparador:** los controles de **Día específico**, **Promedio por periodo** y accesos rápidos de **Últimos 7 días** y **Semana anterior** están en el acordeón **Agregar días y promedios** (cerrado por defecto); las series activas, la gráfica y la tabla se muestran de inmediato.
- **Gráfica multiserie** y **tabla comparativa** con usos, hora pico, usos pico y variación frente a la primera serie (día actual por defecto).
- **Guardar:** conserva la selección en `localStorage` (`seguimiento-usos-comparador-v1`) solo en este navegador; no modifica el HTML ni se publica en GitHub. **Restablecer** vuelve a la selección por defecto y limpia lo guardado localmente.
- **Panel lateral de Vistas:** barra lateral con las tarjetas **Vistas** (`Seguimiento diario` / `Comparar días y promedios`) y **Filtros** en ambas páginas; la vista activa se resalta en azul, conservando el diseño del portal.

## Exclusiones y reglas de datos

- Se excluyen los corredores `Aerosuspendido` y `Sin Identificar` y la zona `Prueba`, igual que en la app original.
- La fuente embebe las curvas horarias de los 21 días para que el filtro de tipo de día y el comparador funcionen con cualquier tipo de día.

## Generación

```powershell
uv run python proyectos/seguimiento-usos/tablero.py
```

Genera `proyectos/seguimiento-usos/index.html` y `proyectos/seguimiento-usos/comparador.html`, listos para el **Catálogo de Reportes**. También se puede ejecutar con `make seguimiento-usos`; `scripts/preparar_portal.py` (`make portal`) copia ambas páginas al portal.

## Pruebas

- `tests/test_seguimiento_usos.py`: cálculo de datos, exclusiones, generación de ambas páginas, contrato HTML autocontenido, guía de ayuda y navegación.
- `tests/test_portal.py`: copia de `index.html` y `comparador.html` al portal.

**Autor:** Ing. Miguel Angel Ortiz Roldan
