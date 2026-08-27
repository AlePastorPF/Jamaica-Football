# Jamaica WNT — Training Load Dashboard

Dashboard de carga de entrenamiento (Training Load) para la Selección Femenina de Jamaica, construido para el equipo de Ciencias del Deporte de la JFF. Es un archivo HTML autocontenido: no requiere backend ni servidor, todos los datos y la lógica están embebidos en el propio archivo.

## Archivos

| Archivo | Descripción |
|---|---|
| `index.html` | Versión completa (uso interno). Incluye botones de carga (upload) de nuevos archivos GPS y de bienestar (Excel/CSV). |
| `coach-view.html` | Versión pública / solo lectura para compartir con el cuerpo técnico. Sin controles de carga de datos. |

Ambas versiones comparten los mismos filtros, gráficos, tablas y el mismo reporte descargable en PDF.

## Cómo usarlo

Simplemente abre `index.html` o `coach-view.html` en cualquier navegador moderno (Chrome, Edge, Safari, Firefox). No hace falta instalar nada ni levantar un servidor.

Para publicarlo con **GitHub Pages**:
1. Sube este repositorio a GitHub.
2. Ve a **Settings → Pages**.
3. En "Branch", selecciona `main` y la carpeta `/ (root)`.
4. GitHub publicará el sitio en `https://<usuario>.github.io/<repositorio>/` (mostrará `index.html` por defecto).

## Funcionalidades principales

- **Filtros múltiples**: Posición, Jugadora, Actividad (con accesos rápidos "Training"/"Match"), Sesión, Periodo, Semana y Temporada.
- **KPIs**: ACWR promedio del equipo, carga semanal, bienestar promedio, jugadoras en riesgo, distancia total, monotonía.
- **Gráficos**: carga semanal y ACWR, carga por actividad, ACWR por jugadora, tendencia de bienestar, carga por posición, explorador de métricas (scatter con ejes seleccionables), velocidad máxima y esfuerzos de sprint.
- **Tablas**: estado de jugadoras (última semana) y desglose de la sesión seleccionada por periodo.
- **Carga de datos** (solo en `index.html`): admite archivos `.xlsx`/`.csv` de carga GPS y de bienestar; detecta automáticamente el formato.
- **Reporte PDF**: descarga un reporte en formato horizontal (landscape) con todos los gráficos y tablas, respetando los filtros activos.

## Notas técnicas

- Construido con HTML, CSS y JavaScript puro (sin frameworks), usando [Chart.js](https://www.chartjs.org/) para los gráficos y [jsPDF](https://github.com/parallax/jsPDF) + [jsPDF-AutoTable](https://github.com/simonbengtsson/jsPDF-AutoTable) para el reporte descargable. `index.html` además usa [PapaParse](https://www.papaparse.com/) y [SheetJS](https://sheetjs.com/) para leer archivos CSV/Excel al cargar nuevos datos.
- Los datos de ejemplo embebidos provienen de los archivos `JWNT_Training_Load_Updated.xlsx` y `JWNT_Wellness_demo.xlsx`. Para actualizar el dashboard con datos reales, usa los botones de carga en `index.html`.
- Al no tener backend, cualquier persona con el archivo puede ver los datos embebidos inspeccionando el código fuente — no lo uses para información confidencial sin protección adicional.

---
Jamaica Football Federation · Sport Science & Performance Unit
