# Monitor C_JSD · Joule Studio Developer

Monitor de seguimiento para la certificación SAP C_JSD. Es un solo `index.html` con HTML, CSS y JS vanilla, sin dependencias externas. Funciona abierto como archivo local y en GitHub Pages.

- **Datos de la guía:** están en el bloque `<script id="cjsd-data">` (`window.CJSD_DATA`), separado del código de la app (`<script id="cjsd-app">`).
- **Progreso:** se guarda en el navegador (localStorage, clave `cjsd-monitor-v1`, `schema: 2`). Un progreso v1 se migra solo al abrir.

## Cómo actualizar el sitio publicado (interfaz web de GitHub)

1. Abre https://github.com/juansanhuezar-web/cjsd-monitor y haz clic en **Add file → Upload files**.
2. Arrastra `index.html` y `README.md` (reemplazan a los actuales). Abajo escribe "Monitor v2" y presiona **Commit changes**.
3. Espera 1 a 2 minutos y abre https://juansanhuezar-web.github.io/cjsd-monitor/ (si ves la versión anterior, recarga con Ctrl+Shift+R).

Tu progreso no se pierde: está en tu navegador, no en el repo. Por seguridad, antes de subir puedes ir a **Datos → Descargar JSON** en la versión actual.

## Changelog

### v2.0 (2026-12-02)

**Contenido**
- Nuevo bloque "Reglas del examen" (Dashboard arriba y colapsable en Monitor), con una sola fuente en los datos y la etiqueta "⚠ Confirmar en learning.sap.com".
- S0.6: se quitó "máx. 60 min" (contradecía el roleplay de hasta 2 h).
- Nueva sección **N8N · Workflow n8n como post-hook** (S6.1–S6.4, entre S3 y S4): crear el workflow (webhook → lógica → notificación), conectarlo como post-hook, probarlo y explicarlo. Incluye un payload de ejemplo para copiar.
- Nuevas tareas **S2.12** y **S3.11**, "Grounding en contexto SAP".
- **Plan B** en cada sección, mostrado bajo el hint.
- Simulacro: bancos **Parte 1a y 1b** (8 preguntas cada uno) que toman la respuesta guía de tu ficha, más las 8 de la Parte 2. Total: 24.
- Plan 24 h: nuevos bloques PRE, P1 y n8n.

**Bugs corregidos**
- Al pasar una tarea de "Hecho" a otro estado (o a "Pendiente"), un modal confirma y desmarca las subtareas. Ya no queda "Pendiente" al 100%.
- Notas y fichas se guardan mientras escribes (debounce de 500 ms) y muestran "Guardado ✓". Lo pendiente también se guarda al cerrar la pestaña.
- La bitácora agrupa las ediciones del mismo campo hechas dentro de 60 s.
- CSS inválido `font:12px inherit` corregido.
- En el Kanban, una tarea N/A muestra "N/A" y no "0%".
- Importar JSON valida la estructura, avisa con un toast si es inválido y pide confirmación antes de reemplazar.
- El buscador usa debounce de 150 ms y solo redibuja la tabla, sin perder el foco ni el cursor.
- Marcar un checkbox actualiza solo esa fila y las barras, sin perder el foco ni el scroll.

**Arquitectura**
- Estado `schema: 2` con `migrate()` desde v1. Conserva tareas, subtareas, notas, fichas, simulacro, bitácora, plan y tareas abiertas.
- Delegación de eventos con `data-action`. No quedan `onclick` ni `onchange` en línea.
- Los IDs S0.1…S5.7 se mantienen. Los nuevos son S2.12, S3.11 y S6.x.

**Sistema visual y vistas**
- Tokens claro/oscuro (sigue al sistema y tiene toggle manual guardado), escala tipográfica 12–40, espaciado de 4 px, radios, sombras y `prefers-reduced-motion`.
- Layout de escritorio (sidebar de 248 px, topbar sticky), tablet (sidebar de íconos de 64 px) y móvil (barra inferior, barra de progreso de 3 px, tareas como cards).
- Topbar con chip del contador de 24 h (ámbar bajo 6 h, rojo bajo 3 h), chip "Listo para Start" con popover de pendientes, tema y teleprompter.
- Dashboard con KPIs con íconos, "Próximo paso", avance por sección (clic para filtrar) y bloqueadas/en curso.
- Kanban con encabezados por estado, drag & drop y selector de estado accesible por teclado.
- Plan 24 h con timer grande, anillo de tiempo consumido, sugerido vs real con desviación y avisos del navegador a 6, 3 y 1 h.
- Fichas lado a lado, con contador de palabras (meta 15–40), botón 🔊 (en-US, 0,95) e indicador de guardado.
- Simulacro de una tarjeta a la vez con pestañas 1a/1b/2/Aleatorio, cronómetro (ámbar a los 60 s, rojo a los 90 s), Revelar, 🔊, Dominada y "Dominadas X/24".
- **Teleprompter** a pantalla completa con fondo negro, texto de 28–40 px (A−/A+), desplazamiento automático y Esc para salir.
- Actividad como timeline por día, con color por tipo y filtro.
- Datos en 3 cards (Respaldo, Restaurar, Zona peligrosa), con la fecha del último respaldo y aviso si pasaron más de 24 h.
- Impresión A4 en blanco y negro con Reglas, Fichas y Q&A de la Parte 2.
- Favicon SVG inline, meta description, theme-color y modal propio con foco atrapado.
- Atajos: `/` buscar · `g` + `m/d/k/p/f/s/a/b` navegar · `t` teleprompter · `?` ayuda · `Esc` cerrar.

**Verificación**
- Lighthouse (Chrome headless): Accesibilidad 100 y Best Practices 100 en Monitor, Dashboard, Simulacro, Fichas y Datos. Sin errores en la consola.
- Sin scroll horizontal en 360, 768, 1024 y 1440 px, en claro y oscuro.
- Se probaron la migración v1 → v2 (estado guardado e importación de un JSON v1), el uso con teclado (Tab, Enter, Espacio, Esc, atajos) y la impresión a PDF.
- Desviación del spec: en modo oscuro, el texto de las pills usa tonos claros de los colores semánticos (p. ej. verde #4ADE80) y `--muted` claro es #5B6A80, para cumplir AA (≥ 4,5:1).
