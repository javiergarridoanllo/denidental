# Skill de Denidental para Muse

Esta carpeta enseña a Muse a usar Denidental (https://javiergarridoanllo.github.io/denidental/): anotar tratamientos por enlace de alta simple o múltiple, aprender tus clínicas y tratamientos desde una copia de seguridad, y analizar tus totales por clínica y mes.

## Texto de arranque (copia y pega en tu asistente)

```
Instálate la skill de Denidental desde https://github.com/javiergarridoanllo/denidental/tree/main/skill y úsala para ayudarme con la app https://javiergarridoanllo.github.io/denidental/ : altas por enlace, backup y análisis. Comprueba si hay versión nueva de la skill al empezar cada tarea y actualízala antes de registrar nada.
```

Funciona en Muse y en cualquier asistente capaz de leer una skill o instrucciones de este tipo y abrir enlaces; cada paso se adapta a lo que la plataforma permita (abrir el móvil, guardar ficheros, comprobar la versión al empezar cada tarea).

## Versión y actualizaciones

Versión de la skill: 1.19.0 (2026-12-26). Al empezar cada tarea de Denidental, y al conectar por MCP, tu asistente descarga el SKILL.md actual desde este repositorio, compara la versión y, si hay una nueva, actualiza su copia y te avisa de qué cambió. Solo debe descargar de este repositorio oficial.

Con la skill instalada, tu asistente puede: anotar tratamientos dictados (alta simple y múltiple), abrirte los enlaces en el móvil, pedirte la copia de seguridad por voz con el enlace de backup para que tú confirmes y elijas destino, guardar tus copias con fecha, aprender tus clínicas y tratamientos, darte totales por clínica y mes, preparar cierres y facturación, avisarte de duplicados y pendientes, y recordarte hacer copia periódica. Con la cuenta de denidental.com conectada también puede completar la ubicación de tus clínicas (migrando la dirección antigua solo con tu permiso), cargar festivos oficiales desde fuente oficial, horario, cierres y vacaciones, darte la previsión del mes con sus supuestos, la rentabilidad básica por hora con sus límites y avisarte de la salud de tu configuración y buenas prácticas, posponiendo lo que no toque ahora, y enseñarte tus logros y el progreso contra los objetivos que tú te pongas, celebrando como máximo un logro y sin compararte con nadie. Nunca guarda nada en la app sin tu confirmación, ni entra en tus chats de WhatsApp.

## Cómo instalarla

1. Descarga esta carpeta `skill/` desde GitHub (o descomprime el zip si te lo pasaron como archivo).
2. Copia la carpeta `denidental/` dentro de `~/workspace/custom-skills/` de tu Muse, de forma que quede `~/workspace/custom-skills/denidental/SKILL.md` junto a su `skill.yaml`.
3. Pídele a tu Muse que la lea. A partir de ahí puedes dictarle cosas como «anótame una pulpotomía y una revisión en mi clínica de hoy».

## Primer uso

Pásale a tu Muse una copia de seguridad reciente de Denidental (Ajustes → copia de seguridad) para que aprenda tus clínicas y tratamientos exactos. La copia puede contener datos fiscales si tu perfil está relleno: trátala como sensible y no la compartas.

Los datos de Denidental viven en tu navegador habitual. Muse genera enlaces de alta que tú abres y confirmas en ese navegador; nada se guarda sin tu toque en Guardar.


## Conectar tu asistente con tu cuenta (app nueva)

Si usas la app nueva de https://denidental.com/, entra en Ajustes → «Conectar mi asistente», copia el texto y pégalo en tu asistente. Él hará la conexión (dirección https://mcp.denidental.com, sin datos técnicos a la vista; si ya estabas conectado con la dirección anterior, sigue funcionando), te pedirá aprobar con tu cuenta y comprobará que funciona diciéndote tus clínicas. Si no consta conexión, la app te lo recuerda como máximo una vez por semana y puedes posponerlo 7 días. Guía con dibujos: https://denidental.com/mcp

Si pides algo que Denidental aún no sabe hacer o algo falla, tu asistente te preguntará «¿Pido esa mejora al equipo de Denidental?» o «¿Reporto ese error al equipo de Denidental?». Solo si aceptas, prepara y envía una incidencia muy detallada y reproducible por el MCP (reportar_mejora), con el contexto de la conversación sanitizado, sin datos de pacientes y sin prometer plazos.

Al importar una copia con importar_backup tu asistente solo la fusiona con lo que ya hay (no borra ni sobrescribe y reimportar no duplica). Sustituir todo lo actual por la copia es excepcional y solo lo haces tú en la app, con backup previo, escribiendo SUSTITUIR y confirmación final; tu asistente te enseña qué se borraría y te deriva ahí, sin ejecutarlo.

## Novedades 1.19.0 (2026-12-26)

Manual de funcionamiento completo por fragmentos: tu asistente puede responder cualquier duda concreta de uso —también con sinónimos o erratas— con la ruta en la app, los pasos y los límites, sin volcar el manual entero ni inventar. La ayuda de la app y el manual web usan el mismo contenido.

## Novedades 1.18.0 (2026-12-26)

Niveles de festivos no aplicables persistidos (declarar/reactivar en dos pasos, también en la app), avisos de solape de turno/vacaciones/cierre sin bloquear salvo duplicado exacto, sustituir copia solo excepcional en la app (el asistente solo fusiona) y dinero coherente: resumen/informe/objetivo/rentabilidad con honorarios efectivos netos de laboratorio según tipo de pago (fijo/medias jornadas/mínimos), solo confirmados hasta hoy.

## Novedades 1.17.0 (2026-12-26)

Festivos oficiales multi-país (España nacional/autonómico/local; Portugal nacional, regional solo Azores/Madeira y municipal; otros países con territorio confirmado a mano, sin inventar códigos), con catálogos locales de España y Portugal y carga manual en la app. Tu asistente también puede enseñarte el borrador de factura sin consumir número, componer el texto de compartir o reclamar una factura sin enviarlo, borrar turnos y conceptos de laboratorio sin uso, y editar clínicas y tratamientos con todos sus campos enseñando el antes y el después. Tu copia de seguridad incluye festivos con sus versiones, cierres, vacaciones y tu barra de navegación.

## Novedades 1.16.0 (2026-12-26)

Logros y objetivos propios: progreso contra metas de honorarios, producción, registros, días trabajados o facturas (mes/año, una clínica o todas), celebraciones pendientes como máximo una y posponibles o desactivables, sin comparación con nadie ni ranking. Tus objetivos viajan en tu copia de seguridad.

## Novedades 1.15.0 (2026-12-26)

Ubicación codificada por clínica con migración guiada de la dirección antigua solo con permiso expreso, festivos oficiales estatal/autonómico/local desde fuente oficial, horario semanal, cierres/puentes y vacaciones, previsión de agenda y facturación con supuestos, rentabilidad básica por hora (sin costes generales, material ni stock), salud de configuración y buenas prácticas con avisos posponibles, alerta semanal de conectar el asistente si no consta conexión y guardarraíles del manual consultable (solo el fragmento de tu problema concreto).
