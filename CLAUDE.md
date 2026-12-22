# CLAUDE.md — Visor de Auditorías de Taller (lives-auditorias-visor)

Las reglas generales de trabajo están en el repo privado `lives-instrucciones` (CLAUDE.md). Este archivo solo describe esta herramienta.

## Qué hace
`index.html` es una **consulta de solo lectura**: "Hojas escaneadas y prendas observadas". Junta las capturas de `lives-auditorias-taller`, las fotos de `lives-auditoria-final` y (desde el 28/10/2026) las de `lives-auditoria-artes`.
- Filtros:
  - Búsqueda libre solo por estilo (desde el 10/11/2026).
  - Cliente, tipo, taller, proceso, color y auditora. El color (desde el 10/11/2026) sirve para escaneos y fotos, antiguos y nuevos; junta los colores sin importar mayúsculas ni espacios sobrantes.
  - Rango de fechas. Si no se elige fecha, la base trae lo más reciente.
- Indicadores: registros, fotos, registros con fotos de prendas y talleres.
- Tarjetas con la regla 500 y lo más reciente arriba.
- Al abrir una tarjeta se ven sus datos y sus fotos, en un visor que permite girar, ampliar y descargar.
- Excel LIVES con lo filtrado.
- No guarda, edita ni borra nada.

## Base de datos (Supabase lives-datos)
- `fotos_listar`: capturas de taller, de las tablas `fotos_registros` y `fotos_archivos`.
- `fotos_listar_final`: fotos de Auditoría Final, de las tablas `auditorias` y `fotos_auditoria`.
- `fotos_listar_artes`: fotos de Auditoría de Artes (FO-256), de las tablas `art_auditorias` y `art_fotos`; tipo "AUDITORIA DE ARTES" (el mismo nombre que el tipo de documento de taller, para que salgan juntas en el filtro). En el detalle muestra Servicio, Resultado y un enlace "Ver reporte FO-256" a `lives-auditoria-artes/ver.html`.
- `fotos_listar_fichas` (22/12/2026, registro `Fi22`): fotos tomadas al medir fichas, de las tablas `fichas_mediciones` y `fichas_fotos`; tipo "MEDIDAS DE FICHA", solo mediciones con foto, sin OP (la medición no la guarda). En el detalle muestra Resultado y Comentario. Almacén `fichas-fotos`. Se llama junto con las otras tres y, si falla, se muestra lo demás con un aviso.
- Las tres se llaman a la vez. Si falla Auditoría Final o Artes, igual se muestra lo demás, con un aviso.
- Fotos: enlaces firmados que vencen en 6 h. Taller usa el bucket `fotos-taller`, Auditoría Final el bucket `auditorias-fotos` y Artes el bucket `artes-fotos`; cada foto trae el nombre de su bucket.

## Quién la usa
Según las entradas por el portal de los últimos 30 días al 21/10/2026: 10 personas. Son supervisoras de calidad (3), auditoras de calidad (3), la digitadora de Calidad Manufactura y personal de Desarrollo.

## Quién puede ver
- Lo decide la función de permiso `fotos_puede_ver()`, con la sesión del portal y la tabla `permisos` (`lives-auditorias-visor` o `lives-auditorias-taller`).
- A Sistemas: `fotos_puede_ver` es la pieza que reemplazan con su seguridad.

## Pendientes vistos al escribir esto (21/10/2026)
- En el detalle, el título usa `GRUPO · ESTILO` sin descartar los vacíos, así que puede salir "undefined". La tarjeta sí los descarta.

## Botones por persona (desde el 02/12/2026)
Bloque `lives-botones` (id `lsBotJs`) en `index.html`; cada pantalla declara sus botones en `window.LS_BOT`. Códigos `ESN-` en `registra_herramientas` (modo `boton`); quién los tiene, en `bot_permisos`; puerta `bot_api`. Se manejan en el Administrador de usuarios. Mientras `libre_hoy` sea verdadero solo anotan el uso, no bloquean. Es candado de pantalla: lo que guarda conserva además su permiso. Si se cambia el texto, id u `onclick` de un botón, revisar su selector.

## Entrada única Escaneos y Fotos (03/12/2026)
`escaneos.html` reúne en pestañas Nuevos (`index.html` de este repo) y Antiguos (`lives-reportes-calidad`), sin cambiarlos. Pestañas por persona: `ESN-VER` y `ESA-VER`. Botón «+ Registrar» (en la barra de arriba también en celular desde el 04/12/2026: flotante quedaba fuera de la vista dentro del marco del portal): abre `lives-auditorias-taller` en una ventana; sale solo con `fotos_puede_capturar()` (sin señal vale la última respuesta guardada). Cerrar la ventana solo la oculta: lo llenado y la cola siguen. En celular, al abrir el registro se sueltan las pantallas de consulta y al cerrar vuelven. Si el celular recarga al volver de la cámara, el registro se reabre (15 min), pero lo no enviado se pierde, igual que en el link directo. Los links directos siguen.
