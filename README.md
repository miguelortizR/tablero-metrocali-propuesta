# Catálogo de Reportes - Oficina de Evaluación

Catálogo institucional de la **Dirección de Operaciones / Oficina de Evaluación** de Metro Cali S.A. Agrupa los tableros por área (**Presidencia**, **Demanda** y **Operaciones**) y cada proyecto vive en su propia carpeta bajo `proyectos/`.

## URLs publicadas

- **Catálogo de Reportes:** https://miguelortizr.github.io/tablero-metrocali-propuesta/
- **Indicadores Presidencia:** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/indicadores-presidencia/
- **Velocidades por Corredor:** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/velocidades-corredor/
- **Tablero de Operaciones — El Pulso de la Ciudad (versión previa, en reestructuración):** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/tablero-operaciones/
- **Salidas de Operación (versión previa, en construcción):** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/salidas-operacion/
- **Seguimiento de usos (diario):** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/seguimiento-usos/
- **Seguimiento de usos (comparar días):** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/seguimiento-usos/comparador.html
- **Predicción de Demanda:** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/prediccion-demanda/
- **Costo de Operación:** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/costo-operacion/
- **Indicadores Operadores (prueba Power BI):** https://miguelortizr.github.io/tablero-metrocali-propuesta/proyectos/indicadores-concesionarios/
- **Velocidades (app real, solo red interna Metro Cali):** http://maortiz:8502

## Estructura multiproyecto

```text
index.html                                    # Catálogo de Reportes por áreas
proyectos/
  indicadores-presidencia/index.html          # Presidencia · Indicadores Presidencia
  velocidades-corredor/index.html             # Presidencia · Velocidades por Corredor
  tablero-operaciones/index.html              # Presidencia · Tablero de Operaciones (El Pulso de la Ciudad, versión previa)
  salidas-operacion/index.html                # Operaciones · Salidas de Operación (versión previa)
  seguimiento-usos/
    index.html                                # Demanda · Seguimiento diario
    comparador.html                           # Demanda · Comparar días y promedios
    README.md
  prediccion-demanda/
    index.html                                # Demanda · Predicción de Demanda
  costo-operacion/
    index.html                                # Operaciones · Costo de Operación
    README.md
    datos/costo_ruta_hora_<año>.csv.gz        # Detalle diario para exportación CSV
  indicadores-concesionarios/
    index.html                                # Operaciones · Indicadores Operadores (Power BI)
  README.md                                   # convenciones de carpetas
```

## Convenciones del portal

- **Tema claro por defecto** en el catálogo y en los tableros del portal; el usuario puede cambiar a oscuro y la preferencia se guarda en el navegador (`localStorage`).
- **Encabezado común** en los tableros activos: franja azul superior, logo `M`, título y subtítulo propios, y botones de icono para **Volver al catálogo**, **Imprimir**, **Ayuda y mantenimiento** y **Tema**.
- Cada tablero incluye una **guía de ayuda y mantenimiento** en modal de dos columnas con medidas, fórmulas y contacto `maortiz@metrocali.gov.co`.
- **Costo de Operación**, **Seguimiento de usos** y **Predicción de Demanda** usan una barra lateral con tarjetas **Vistas** y **Filtros**, siguiendo el patrón del Tablero de Operaciones con el diseño claro/oscuro del portal.
- En **Seguimiento diario**, **Usos por hora** se muestra completa en la primera pantalla y **Usos últimos 21 días** está debajo como acordeón desplegable. En **Comparar días y promedios**, la configuración y las series activas están dentro de la tarjeta **Filtros**; los filtros permanecen siempre visibles y solo la configuración es acordeón.
- En **Indicadores Presidencia**, al usar **Profundizar**, el botón de retorno, la flecha del encabezado y el botón Atrás del navegador regresan a la vista principal de Presidencia (Batería y Metas); el catálogo solo se abre desde la vista principal.
- **Predicción de Demanda** se ubica en el área **Demanda** con vistas de **Sistema** y **Rutas** (solo inferencia) y su guía de ayuda y mantenimiento.
- **Tablero de Operaciones** se ubica en el área **Presidencia**, marcado **En reestructuración** (borde punteado ámbar), con la **imagen de El Pulso** en el icono y botón **Abrir versión previa** que enlaza localmente a `proyectos/tablero-operaciones/`; corresponde a **El Pulso de la Ciudad** (DANE).
- En el área **Operaciones** están **Costo de Operación**, **Salidas de Operación** (tarjeta sombreada **En construcción**, versión previa local y contacto **Eric Edward Mosquera Carabali** · `emosquera@metrocali.gov.co`), **Velocidades** (enlace a la app real en `http://maortiz:8502`, solo red interna Metro Cali) e **Indicadores Operadores** (prueba Power BI).
- Todas las tarjetas del catálogo comparten la misma estructura: icono + insignia, título, descripción, última actualización y pie con área/contacto y llamada a la acción.
- Todo es HTML estático autocontenido: fuentes, logo, estilos y datos viajan dentro de los archivos, sin CDN ni recursos externos (salvo la envoltura Power BI y el enlace LAN documentados).
- Los enlaces internos llevan `?v=<marca>` para evitar que el navegador muestre una versión anterior en caché.
- La documentación completa de estructura, generación y publicación está en el repositorio fuente (`docs/PORTAL_TABLEROS.md`).

## Publicación

GitHub Pages: https://miguelortizr.github.io/tablero-metrocali-propuesta/
