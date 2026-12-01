# Suite iTALKPTT — Batch 1 · Ajuste 3 (radio y Rastreo GPS)

Versión basada en `Batch1_Ajuste2_Branding`, preservando los cuatro módulos y el estilo corporativo. No incorpora inicio de sesión ni código de Supabase.

## Cambios
- Pantalla temporal de carga con el **GIF de radio** proporcionado en el HTML de branding original: inicio, navegación entre módulos, procesamiento de archivos y limpieza de datos. No retrasa artificialmente la operación de análisis.
- Corrección del lector CSV de **Drives and Stops / Posición de parada**: admite coordenadas en una sola celda o separadas en dos columnas cuando no están entrecomilladas.
- Numeración cronológica de **todas las paradas GPS válidas**, incluso las menores de dos minutos. El panel lateral permite seleccionar una parada y abrir su ficha.
- Tramos dibujados entre posiciones conocidas antes/después del movimiento. **Son líneas aproximadas**, nunca la geometría real de las calles recorridas; el CSV no aporta coordenadas intermedias.
- Las capas de paradas y ruta pueden mostrarse aun con el proveedor de mosaicos deshabilitado (`Sin mapa`). Google Maps requiere clave propia y facturación habilitada.

## Publicar una actualización en GitHub + Cloudflare Pages
1. **Respalda** el `index.html` actual del repositorio `Brandon-Tech1-iTALKPTT/Suite-Dashboard`.
2. Descomprime este ZIP. En GitHub abre `index.html` del repositorio, elige **Edit this file**, pega el contenido del nuevo `index.html` o usa Upload files para reemplazarlo, y confirma **Commit changes** en `main`.
3. Si el repositorio está conectado a Cloudflare Pages, se publicará automáticamente en `https://suite-dashboard.pages.dev/` tras el despliegue exitoso.
4. Recarga con **Ctrl+Shift+R** y comprueba que los cuatro módulos sigan funcionando.
5. En Rastreo GPS carga el CSV `Drives and Stops - Patria 1- 660.csv`; verifica paradas con coordenadas, lista cronológica y líneas de movimiento.
6. Si el mapa de fondo no aparece, selecciona **Sin mapa**: las paradas y los tramos deben seguir visibles. Para calles es necesario un proveedor de mapas disponible y autorizado.

### Privacidad
Los reportes siguen analizándose en el navegador. El hosting estático por sí solo **no es un sistema de login** ni una nube privada. No subas informes de clientes al repositorio público.

### Límites
No afirma que el recorrido pase exactamente por las líneas rectas mostradas; no hay telemetría GPS intermedia en el CSV. La versión no elimina el acceso público a la URL ni agrega control de usuarios.
