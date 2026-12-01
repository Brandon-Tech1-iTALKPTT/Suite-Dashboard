# iTALKPTT | Suite de Dashboards — Batch 1, Ajuste 2 (Branding)

**Archivo de producción estática:** `index.html` (raíz del repositorio).  
**Fecha:** 30 de noviembre de 2026.  
**Versión base:** Batch 1 — Ajuste 1.

## Alcance de esta revisión

- Identidad visual homologada con el HTML de **iTALKPTT Servicio Técnico** entregado como referencia: logotipo institucional blanco/azul, azul #1F7CC0, azul marino #12263A, base clara #F4F7FB, tipografías Inter / Made Tommy y estados con colores institucionales.
- Cabecera de navegación y cuatro módulos mantienen su funcionalidad original y los controles de idioma/tema.
- No se incorporan credenciales, scripts, conexiones Supabase, catálogos ni permisos de **Servicio Técnico**: ese proyecto es independiente.
- El análisis de CSV/Excel sigue realizándose en el navegador. La URL pública no significa almacenamiento de informes en Cloudflare.

## Cómo instalar en GitHub y Cloudflare Pages

1. Descomprime el ZIP en tu equipo.
2. Abre **GitHub → New repository**, asigna un nombre distinto al proyecto Servicio Técnico, por ejemplo `italkptt-suite-dashboards`.
3. Sube **`index.html`** y **`README.md`** a la raíz del repositorio mediante **Add file → Upload files → Commit changes**. **No subas el ZIP como único archivo:** Cloudflare necesita `index.html`.
4. En el panel de Cloudflare, abre **Workers & Pages → Create application → Pages → Connect to Git** (los nombres pueden variar ligeramente). Autoriza GitHub y elige el repositorio nuevo.
5. Framework preset: **None**. Build command: **vacío** (si obliga a proporcionar uno, `exit 0`). Build output directory: **`.`** (raíz) y production branch `main`.
6. Guarda y despliega. Visita la URL `https://<proyecto>.pages.dev` que Cloudflare te proporcione.
7. Para actualizar, reemplaza y confirma `index.html` en el mismo repositorio. Cloudflare desplegará automáticamente el nuevo commit.

## Pruebas obligatorias tras publicar

- Abrir y cambiar entre Checklist, ShiftHero, PatrolSync y Rastreo GPS.
- Verificar el logotipo, textos, contraste y controles de idioma / modo claro y oscuro.
- Importar un archivo ficticio o de prueba en cada módulo; comprobar filtros, periodos, KPIs y exportación.
- En ShiftHero, crear un turno y verificar que persiste después de recargar en el **mismo navegador y dominio**.
- En Rastreo GPS, confirmar la carga del mapa, paradas numeradas y ventanas emergentes. Google Maps necesita su propia API Key de dominio; publicar por HTTPS NO activa el mapa automáticamente.
- Confirmar apertura de borradores de Gmail/Outlook si se usan; **no se envían mensajes automáticamente**.

## Seguridad y límites

- El sitio **Pages puede ser accesible públicamente** aunque el repositorio GitHub sea privado. No cargar datos reales hasta decidir controles de acceso y políticas de privacidad.
- Los informes CSV/XLSX cargados se procesan en el navegador. El almacenamiento local depende de navegador, origen y permisos; no se sincroniza entre computadoras.
- NO incluir claves secretas de Google Maps o de servicios backend en GitHub. Las claves de JavaScript de mapas, si se utilizan, deben restringirse por HTTP referrer y por API, y monitorearse.
- El mapa callejero o satelital depende de servicios de terceros y su disponibilidad y condiciones de uso. Verificar en la URL publicada.
- La suite sigue siendo un reporteador operativo. Sus indicadores de jornada, cumplimiento y nómina son preliminares y requieren validación antes de decisiones laborales o pagos.

## Conservación de proyecto previo

No sobrescribir `italkptt-servicio-tecnico` ni subir el HTML de Servicio Técnico junto con esta suite. Ese archivo se utilizó **solo para referencia visual**. El README entregado por Servicio Técnico describía procedimientos de base de datos ajenos a esta suite.
