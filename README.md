# Suite iTALKPTT — Batch 1 / Ajuste 4 — Trazabilidad GPS + Paradas

## Cambios
- Rastreo GPS admite **HTML** exportado por Cloud Command además de CSV/XLSX/PDF.
- El HTML contiene en este ejemplo 11,428 posiciones GPS y una tabla de 398 periodos (199 detenidos, 199 en movimiento).
- Se representa la secuencia registrada en el mapa y se superponen las paradas cronológicas numeradas.
- Al hacer clic en una parada se muestran entrada, fin, duración y coordenadas; se puede centrar desde la lista.
- Si se cargan CSV/XLSX/PDF sin puntos GPS intermedios, la app sigue dibujando segmentos **aproximados**, no calles inventadas.
- Interrupciones de más de 20 minutos entre posiciones no se unen como si el equipo hubiera recorrido la línea.
- No se ejecuta código del HTML importado ni se usa el token Mapbox de su contenido. Los archivos se leen localmente.
- Se mantuvieron los otros tres módulos, controles de idioma/tema y branding sin agregar inicio de sesión.

## Publicar (GitHub + Cloudflare Pages)
1. Descomprime este ZIP. En tu repositorio GitHub `Brandon-Tech1-iTALKPTT/Suite-Dashboard`, sustituye el `index.html` con el contenido de este paquete y sube el README.
2. Confirma los cambios con **Commit changes** sobre `main`. Cloudflare Pages redeplegará automáticamente.
3. Abre `https://suite-dashboard.pages.dev/` y fuerza actualización con Ctrl+Shift+R.
4. En Rastreo GPS, carga el archivo HTML exportado por Cloud Command; comprueba número de puntos GPS y de paradas. Usa los filtros para ver un solo día.

## Limitaciones
- El HTML de prueba abarca **octubre de 2026**, mientras que el CSV anterior que se compartió correspondía a **noviembre**. No mezclar periodos si se pretende analizar una fecha concreta.
- La línea sigue puntos GPS reales; no garantiza identificar exactamente qué carril o calle se recorrió entre dos muestras.
- Los mapas base usan proveedores externos; la integración definitiva de Google Maps requiere configuración autorizada.
- No se guarda la importación en la nube ni en una base de datos. No subir archivos reales al repositorio.
- Se requiere validación final en Cloudflare con el reporte original; las pruebas automatizadas locales no verifican proveedores externos.
