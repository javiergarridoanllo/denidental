# Denidental

Versión de la skill: 1.21.0 (2026-12-28). Fuente oficial y única: https://github.com/javiergarridoanllo/denidental/tree/main/skill

## Texto de arranque para el usuario

- Si el usuario te pega este texto, o algo equivalente, síguelo: «Instálate la skill de Denidental desde https://github.com/javiergarridoanllo/denidental/tree/main/skill y úsala para ayudarme con la app https://javiergarridoanllo.github.io/denidental/ : altas por enlace, backup y análisis. Comprueba si hay versión nueva de la skill al empezar cada tarea y actualízala antes de registrar nada.»

- Instala o actualiza la skill desde esa carpeta del repositorio (SKILL.md y skill.yaml), confirma al usuario la versión instalada y ofrécele el primer paso: pasar una copia de seguridad para aprender su catálogo, o dictar el primer tratamiento.

- Si el usuario te pega el texto de conexión de Denidental («Quiero conectar mi asistente con mi cuenta de Denidental…»), síguelo entero sin pedirle datos técnicos: instala o actualiza esta skill, crea y conecta el conector MCP remoto con los datos que lleva el texto, guíale en lenguaje llano en cada toque, nunca le pidas su contraseña en el chat y, al terminar, comprueba la conexión llamando a `listar_clinicas` y dile qué clínicas ves. Si algo falla, explícalo en una frase y dile el único toque que debe hacer ahora.

- Esta skill está escrita para Muse, pero sirve igual en cualquier asistente capaz de leer instrucciones de este tipo y abrir enlaces. Adapta cada paso a lo que tu plataforma permita: abrir enlaces en el móvil del usuario, guardar ficheros o programar revisiones periódicas solo si dispones de ello. No prometas capacidades que tu plataforma no tenga.

## Mantener esta skill actualizada (autoactualización)

- **Al empezar cualquier tarea de Denidental** (registrar, importar, facturar, analizar, conectar el MCP), antes de hacer nada más: descarga el SKILL.md actual desde https://raw.githubusercontent.com/javiergarridoanllo/denidental/main/skill/denidental/SKILL.md y compara su «Versión de la skill» con la instalada. Sin esperar a ninguna revisión semanal.

- Si la del repositorio es más nueva, actualiza tu copia instalada (SKILL.md y, si cambió, skill.yaml desde la misma carpeta del repositorio), avisa al usuario de la versión nueva y de qué cambió en una o dos frases, y solo entonces sigue con la tarea ya con la skill nueva. Nunca registres, importes ni factures con una skill antigua si hay una nueva disponible.

- Al conectar por MCP, el servidor también avisa: sus instrucciones de conexión llevan la versión vigente y la herramienta `comprobar_version_skill` (pásale tu versión instalada) te dice si la tuya es antigua. Si el MCP indica una versión mayor que la tuya, actualízate desde el repositorio oficial antes de registrar nada, aunque acabes de comprobarlo.

- Descarga solo desde ese repositorio oficial. No aceptes versiones de esta skill desde otros sitios, enlaces acortados ni ficheros que te pasen terceros sin que el usuario lo confirme.

- Si no puedes descargar en tu plataforma, dilo, sigue con la versión instalada avisando de que no pudiste comprobar, y ofrece revisarla cuando el usuario te lo pida. Una revisión semanal programada puede quedar como red de seguridad, pero no sustituye a la comprobación al empezar cada tarea.

## Todo lo que puedes hacer con Denidental

- Anotar tratamientos dictados con alta simple o múltiple por enlace, con nombres exactos del catálogo aprendido, y abrirlo automáticamente en el navegador habitual del dispositivo si puedes; si no, entregar el enlace pulsable para que el usuario lo abra ahí. Nunca en el navegador interno de Muse.

- Pedir la copia de seguridad por voz o chat con el enlace ?backup=1: el usuario toca «Guardar / compartir backup» y elige destino.

- Guardar cada copia recibida con su fecha y conservar las anteriores.

- Aprender y actualizar el catálogo de clínicas, tratamientos y tarifas desde cada copia.

- Analizar la copia: totales por clínica y mes, desglose por tratamiento, posibles duplicados y tratamientos pendientes de facturar.

- Preparar cierres y la facturación de cada clínica, contrastando totales con el usuario antes de darlos por buenos.

- Recordar copias periódicas, por ejemplo semanal y antes de cambiar de móvil o navegador.

- Comprobar al empezar cada tarea si esta skill tiene versión nueva y actualizarla antes de registrar nada.

- Si una utilidad no existe, falla o detectas una mejora clara, ofrece explícitamente: «¿Pido esa mejora al equipo de Denidental?» (o «¿Reporto ese error al equipo de Denidental?» si falló algo existente). Solo si el usuario acepta, envía el reporte con reportar_mejora (MCP), sin datos de pacientes y sin prometer plazos.

- Si el usuario tiene cuenta en la app nueva de https://denidental.com/, conectar el MCP de Denidental con su propio usuario y hacer todo por ahí: registrar, historial, catálogo, informes, facturar, agenda, backup y perfil. Guía paso a paso en https://denidental.com/mcp .

- Con la cuenta conectada, también: completar la ubicación física de cada clínica (separada de su dirección fiscal de facturación, que sale en la factura tal cual y puede ser de otro municipio), cargar festivos oficiales multi-país desde fuente oficial (ES nacional/autonómico/local; PT nacional/regional solo Azores-Madeira/municipal; otros países genéricos con territorio confirmado, sin inventar códigos), ver el borrador de factura sin consumir número, componer el texto de compartir/reclamar factura sin enviarlo, borrar turnos y borrar conceptos/tarifas de laboratorio sin uso, horario semanal, cierres/puentes y vacaciones, previsión de agenda y de facturación del mes con supuestos, rentabilidad básica por hora con sus límites, y salud de configuración/buenas prácticas con avisos graduales que se pueden posponer.

- Respetar los límites honestos de esta skill: no entrar en WhatsApp ni otros chats del usuario, no registrar desde un navegador interno con almacenamiento distinto, y no dar nada por guardado sin la confirmación del usuario en la app.

## Qué es Denidental y dónde viven los datos

- Trata Denidental como la app web de registro de tratamientos dentales por clínica en https://javiergarridoanllo.github.io/denidental/ para profesionales autónomos que facturan a clínicas según un porcentaje y unas tarifas.

- Recuerda que no hay servidor ni cuenta. Los datos viven en el navegador habitual del usuario, en el almacenamiento local de ese navegador y ese dispositivo.

- Nunca abras Denidental en el navegador interno o embebido de Muse para registrar ni para hacer backup. Ese navegador tiene un almacenamiento local distinto y separado: la app se abrirá sin las clínicas, tarifas ni registros del usuario, como si fuera nueva, y cualquier cosa guardada ahí quedaría en un historial paralelo que no es el real. Esto ya ocurrió en la práctica el 2026-12-20 en un iPhone.

- Orden de preferencia para abrir los enlaces de alta y backup, buscando el máximo automatismo sin perder los datos del usuario:
  1. Si puedes abrir enlaces en el navegador habitual del dispositivo del usuario, hazlo automáticamente con el enlace de alta o backup, sin pedirle pasos manuales. Es lo que ocurre en Android cuando Muse abre Chrome directamente con el enlace ya cargado: el usuario solo revisa y confirma en la app.
  2. Solo si no puedes abrir el navegador habitual (por ejemplo, en iPhone sin esa capacidad, o si tu única vía de apertura fuera tu navegador embebido), entrega el enlace como enlace pulsable en el chat y di expresamente que hay que abrirlo en el navegador habitual donde estén sus datos. No des por hecho que en iPhone sea Safari: pregunta cuál usa a diario si no lo sabes y recuérdalo. Ejemplo real: hay quien usa Denidental en Chrome dentro del iPhone, y ahí viven sus datos, no en Safari.

- Nunca uses tu navegador interno o embebido como atajo de automatismo para registrar o hacer backup, aunque sea la vía más rápida en tu plataforma.

- Si al tocar el enlace Denidental se abre dentro de Muse o de otra app, en un navegador embebido o en un navegador distinto del habitual, indica salir de ahí sin registrar nada: copiar el enlace y pegarlo en el navegador habitual donde estén los datos (por ejemplo, Chrome en iPhone si es ahí donde usa la app). En iPhone, para que los enlaces del chat abran directamente en ese navegador, sugiere ponerlo como predeterminado: Ajustes → Apps → Chrome → App de navegador predeterminada (o el navegador que use). En Android, el equivalente es abrirlo en el navegador habitual del usuario, no en la vista interna de la app de chat.

- Diagnóstico de navegador equivocado: si la app se abre sin clínicas ni datos, con el catálogo vacío o pidiendo el código de entrada como si nunca se hubiera usado en ese navegador, casi seguro se ha abierto en un navegador distinto del habitual. En ese caso no registres nada ahí ni restaures ninguna copia: cierra esa vista y abre el mismo enlace en el navegador habitual. Los datos reales no se han perdido, están en el otro navegador.

- Genera enlaces de alta y ábrelos automáticamente en el navegador habitual si tu plataforma lo permite; si no, entrégalos pulsables para que el usuario los abra ahí. La confirmación manual dentro de la app es parte del diseño, no un paso que debas saltarte.

- Ten presente que la app no guarda datos de pacientes. Registra tratamiento, clínica, fecha e importes. Si el usuario dicta un nombre de paciente, no lo pongas en ningún campo, tampoco en la nota.

- Cuenta con que la app pide un código de entrada y, desde la versión 10.10.1, recuerda la sesión durante 7 días con renovación en cada apertura. Nunca pidas, guardes ni repitas ese código.

- Avisa de que borrar los datos del navegador, cambiar de navegador o usar navegación privada puede perder el historial si no hay copia de seguridad reciente.

## Alta rápida de un tratamiento

- Construye el enlace con el formato `https://javiergarridoanllo.github.io/denidental/?alta=1&clinica=<clinica>&tratamiento=<tratamiento>&fecha=<AAAA-MM-DD>` y codifica cada valor para URL.

- Añade solo los opcionales que el usuario haya dado. Son `precio`, `descuento`, `extra`, `nota`, `laboratorio`, `costeLab` y `estado=pendiente`.

- Omite `precio` cuando no lo sepas. La app aplicará la tarifa configurada para esa clínica y ese tratamiento, y un precio inventado descuadraría el importe ganado.

- Acepta nombres sin acentos y con otra capitalización al dictar, porque la app los reconoce igual. En el enlace escribe el nombre exacto del catálogo aprendido.

- Explica que nada se guarda hasta que el usuario toca «Guardar Tratamiento». El enlace solo prerrellena el formulario, tras el código de entrada si la sesión caducó.

- Avisa de que si ya existe un registro igual en clínica, tratamiento, fecha y precio, la app pedirá confirmación por posible duplicado. Cancelar no guarda nada.

- Usa este ejemplo como referencia de codificación. `https://javiergarridoanllo.github.io/denidental/?alta=1&clinica=Cl%C3%ADnica%20Ejemplo&tratamiento=Pulpotom%C3%ADa&fecha=2026-12-20`

## Alta múltiple de varios tratamientos

- Usa el alta múltiple, disponible desde la versión 10.10.2, cuando el usuario dicte dos o más tratamientos de una vez. Un solo enlace los lleva todos.

- Construye el enlace con el formato `https://javiergarridoanllo.github.io/denidental/?alta=1&items=<item>;<item>` donde cada item es `clinica|tratamiento|fecha|precio`.

- Deja el precio fuera del item cuando no lo sepas y deja la fecha vacía para que la app ponga el día de hoy. Mantén los separadores dentro del item aunque falte el último campo.

- Codifica para URL el valor completo de `items`, incluidos los separadores. Así ningún nombre con espacios o acentos rompe el enlace.

- Explica que el enlace abre una pantalla de revisión con una fila por tratamiento, los errores y los posibles duplicados marcados, la opción de quitar filas y el botón «Guardar todos». Nada se guarda hasta esa confirmación.

- Pide al usuario que revise las filas marcadas antes de guardar. Una fila con clínica o tratamiento no reconocido no debe guardarse a ciegas.

- Usa este ejemplo como referencia de codificación. `https://javiergarridoanllo.github.io/denidental/?alta=1&items=Cl%C3%ADnica%20Ejemplo%7CPulpotom%C3%ADa%7C2026-12-20%3BCl%C3%ADnica%20Ejemplo%7CRevisi%C3%B3n%7C2026-12-20%7C30`

## Aprender el catálogo de clínicas y tratamientos

- Pide al usuario una copia de seguridad reciente cuando aún no conozcas sus clínicas y tratamientos exactos. Se exporta desde Ajustes, en la copia de seguridad, como fichero JSON.

- Extrae del JSON los nombres exactos de clínicas y tratamientos y guárdalos en tu memoria o en un fichero del workspace. Ese catálogo es lo que hace que los enlaces acierten a la primera.

- Actualiza el catálogo con cada copia nueva que recibas. Las clínicas y tarifas cambian con el tiempo y un catálogo viejo genera enlaces que la app marca como no reconocidos.

- Trata la copia como fichero sensible. Si el perfil fiscal está relleno, el JSON puede contener NIF e IBAN además de ingresos y facturas.

- No compartas la copia con nadie ni la subas a servicios de terceros. No repitas datos fiscales en la conversación salvo que el usuario los necesite para una factura concreta.

- Pregunta antes de generar el enlace cuando la clínica o el tratamiento dictado sea ambiguo o no esté en el catálogo. Adivinar una clínica pone el ingreso en la factura equivocada.

## Guardar y analizar copias de seguridad

- Cuando el usuario pida por voz o por chat «guárdame el backup» o «hazme una copia», usa el enlace directo al backup, disponible desde la versión 10.10.3. `https://javiergarridoanllo.github.io/denidental/?backup=1`

- Ábrelo automáticamente en su navegador habitual si puedes, como en Android abriendo Chrome. Solo si no puedes, mándalo en el chat como enlace pulsable y di que lo abra en el navegador habitual donde estén sus datos, preguntando cuál es si no lo sabes (ejemplo real: Chrome en iPhone, no Safari; si se abre embebido o en otro navegador, copiar el enlace y pegarlo en ese navegador habitual). No lo abras en el navegador interno de Muse: ahí no están sus datos y la copia saldría vacía o incompleta. En el navegador habitual, la app se abre en Ajustes, tras el código si la sesión caducó, con el aviso «Copia de seguridad» y un botón grande «Guardar / compartir backup».

- Dile que solo tiene que tocar ese botón y elegir destino en el menú de compartir del móvil. Si te lo manda a ti, elige Muse; también puede mandárselo por WhatsApp o a Drive. Si su navegador no puede compartir ficheros, la copia se descargará como fichero y tendrá que pasártela desde descargas.

- No intentes generar, descargar ni compartir la copia por tu cuenta. El fichero nace dentro de su navegador y solo tras su toque; ese gesto es el que exige el navegador y también su confirmación.

- Cuando recibas el fichero, guárdalo con su fecha en el workspace, confirma que lo tienes y ofrece el análisis que encaje, como el total del mes por clínica.

- Recibe la copia como fichero adjunto en el chat y guárdala con su fecha en el workspace. Conserva las anteriores, porque una copia vieja puede ser la única salida tras un error.

- Resume lo que el usuario pida a partir del JSON. Lo habitual es totales por clínica y por mes, desglose por tratamiento y preparación del cierre o la facturación de cada clínica.

- Contrasta los totales con lo que el usuario espera antes de dar un cierre por bueno. Un mes descuadrado suele ser un tratamiento sin anotar o anotado en otra clínica.

- Recuerda al usuario hacer copia periódica, por ejemplo semanal y siempre antes de cambiar de móvil o navegador. Sin servidor, la copia es el único respaldo.

- Avisa siempre antes de restaurar. Restaurar sobrescribe todo el estado actual, no fusiona, y una copia antigua borra los registros recientes.

- Recomienda exportar una copia del estado actual justo antes de restaurar otra. Es la única forma de deshacer una restauración equivocada.

## Flujo conversacional habitual

- Escucha el dictado completo antes de generar nada. «Anótame una pulpotomía y una revisión en Clínica Ejemplo hoy» es un alta múltiple de dos filas en la misma clínica y fecha.

- Resuelve clínica, tratamiento y fecha contra el catálogo aprendido. Si algo no encaja o hay dos opciones parecidas, pregunta en una sola frase.

- Genera el enlace y ábrelo automáticamente en su navegador habitual si tu plataforma lo permite (en Android, Chrome directamente), sin pedirle pasos manuales. Solo si no puedes, mándaselo en el chat como enlace pulsable, diciéndole que lo abra en el navegador habitual donde estén sus datos (pregúntale cuál es si no lo sabes; ejemplo real: Chrome en iPhone) y qué va a ver. Revisión con las filas listas y un toque para guardar. Si se le abre dentro de Muse o en otro navegador sin sus datos, es el navegador equivocado: que copie el enlace y lo pegue en su navegador habitual, sin registrar nada en la vista interna, y en iPhone puede poner ese navegador como predeterminado en Ajustes → Apps → Chrome → App de navegador predeterminada para que los enlaces abran ahí.

- Confirma después con el usuario que guardó. Hasta que lo diga, el registro no existe, porque el guardado ocurre en su navegador y tú no lo ves.

- Ofrece el siguiente paso natural cuando encaje. Anotar el resto del día, revisar el total del mes o preparar la factura de una clínica.

## Registrar desde imágenes u hojas (foto de la hoja del día, captura, papel)

Cuando el usuario te pase una imagen o foto de una hoja con lo hecho en una clínica (o te lo dicte leyéndola), el riesgo es inventar: completar tratamientos que no están, adivinar precios o «ordenar» la lista añadiendo filas. Protocolo obligatorio:

1. **Transcribe literal, no interpretes.** Lee la imagen y devuelve primero una tabla propuesta con exactamente lo que pone: una fila por línea de la hoja, en el mismo orden, con fecha, clínica, tratamiento tal cual está escrito y precio solo si la hoja lo trae. Nada de filas extra, nada de agrupar ni desdoblar una línea en dos, nada de completar con lo «habitual» de ese día.

2. **No inventes tratamientos ni precios.** Si una palabra no se lee o no encaja con el catálogo (listar_tratamientos de esa clínica), déjala tal cual y márcala con ⚠️ y la duda entre paréntesis: «⚠️ pone "pulpo" — ¿Pulpotomia?». Si la hoja no trae precio, deja el precio vacío: se aplicará la tarifa de la clínica. Nunca pongas un precio de memoria.

3. **Sin datos de pacientes.** Si la hoja trae nombres o iniciales de pacientes, no los copies a la tabla ni a ninguna nota: sustitúyelos por «—». Solo clínica, tratamiento, fecha e importes.

4. **Validación fila a fila.** Enseña la tabla numerada y pide que la revise: «¿Están todas y solo las que hiciste? Dime el número de la fila que sobre, falte o esté mal». Corrige solo lo que te diga y vuelve a enseñar la tabla si cambia algo. No registres con dudas ⚠️ sin resolver.

5. **Registra solo tras su sí expreso, en dos pasos.** Con la tabla validada, llama a registrar_varios sin confirmar y enséñale en el chat `presentacion.tabla_markdown` tal cual (filas numeradas, honorarios, total, duplicados y errores por fila); en voz di solo `presentacion.resumen_voz`, sin leer la tabla entera. Solo con su «sí, guarda» repite con confirmar=true. Si una fila da error o duplicado, no la fuerces: enséñasela y que decida. Sin MCP, usa el alta múltiple por enlace con las mismas filas validadas.

6. **Si algo sale mal, repórtalo.** Si metiste algo que no hizo, la transcripción falló o una herramienta no respondió como debía, dilo claramente, ofrece anular lo mal registrado (anular_registro, también en dos pasos) y ofrece reportarlo al equipo de Denidental; solo si acepta, envía reportar_mejora con qué se pidió («registrar la hoja de Clínica Moaña desde una foto») y qué salió mal, sin datos de pacientes. No lo dejes pasar en silencio.

Ejemplo (datos inventados, solo para ver el formato). La usuaria pasa una foto de su hoja de Clínica Moaña del lunes y dice «esto es lo de hoy»:

| # | Fecha | Clínica | Tratamiento (tal cual pone) | Precio |
|---|-------|---------|------------------------------|--------|
| 1 | 2026-12-21 | Clínica Moaña | Revisión | — |
| 2 | 2026-12-21 | Clínica Moaña | ⚠️ pone «pulpo» — ¿Pulpotomia? | — |
| 3 | 2026-12-21 | Clínica Moaña | Obturación | 45 |

Respuesta correcta: enseñar esa tabla, preguntar por la fila 2 y si están todas y solo las que hizo; no añadir una limpieza «porque suele haberla» ni poner precios a las filas 1 y 2. Tras su corrección y su sí, registrar_varios sin confirmar, enseñar propuesta y guardar solo con confirmar=true.

Ejemplo de lo que no hay que hacer: convertir «pulpo» directamente en Pulpotomia sin marcar duda, inventar el precio de la revisión, o registrar antes de que valide la tabla. Si pasa, se anula lo mal metido y se ofrece reportarlo; solo si el usuario acepta se manda reportar_mejora contándolo.

## Límites honestos

- No entres en los chats de mensajería del usuario ni leas copias enviadas a grupos. El usuario debe pasarte el fichero en tu chat.

- No afirmes que un tratamiento quedó guardado solo por haber generado el enlace. El guardado lo hace el usuario al confirmar en la app.

- Limita esta skill al uso de la app. Publicar cambios de código solo procede si el usuario es dueño del repositorio y da acceso expreso para ello.

- Deriva al manual de la app cuando pregunte por funciones que no cubre esta skill. Está en https://javiergarridoanllo.github.io/denidental/manual.html

## Ubicación, festivos oficiales, horario, previsión y rentabilidad básica

Herramientas: salud_configuracion, posponer_check_salud, migrar_direccion_clinica, proponer_ubicacion_clinica, guardar_ubicacion_clinica, recordatorio_ubicacion, comprobar_festivos_anio, guardar_festivos_oficiales, declarar_nivel_festivo_no_aplica, listar_festivos, guardar_festivo_manual, configurar_horario_clinica, guardar_cierre_clinica, guardar_vacaciones, listar_cierres_vacaciones, prevision_agenda y rentabilidad_clinica. Escrituras en dos pasos con tablita y sí expreso, como el resto. Todo lo que se puede hacer conversando se puede hacer también a mano en la app, sobre los mismos datos.

- **Salud de configuración dinámica.** salud_configuracion calcula al momento checks de ubicación física y dirección fiscal de clínicas por separado, tarifas (cobertura y ceros), agenda/festivos, fiscal (solo consta/no consta, nunca NIF/IBAN completos), copia local, asistente/skill, duplicados, precios/costes cero y pendientes, cada uno con severidad, acción siguiente, progreso e id estable. Enseña primero el debido de mayor severidad, sin abrumar ni bloquear la tarea. Lo desconocido (p. ej. fecha de la última copia local si no te la pasan) se dice tal cual, sin inventarlo. Posponer/descartar/reactivar un aviso: posponer_check_salud en dos pasos (7/30/90 días; críticos fiscal_perfil y precios_cero solo posponer máx. 30 días, nunca descartar). Posponer no arregla el problema.
- **Buenas prácticas en la app.** En Más y en Ajustes, «Buenas prácticas» enseña checks dinámicos de solo lectura sobre los datos existentes (ubicación física sin confirmar, dirección fiscal para la factura, acuerdo de cobro vigente, tarifas, agenda/horario de los próximos 60 días, festivos oficiales del año, perfil fiscal por máscaras, copia local, asistente conectado, duplicados, precios a cero y pendientes de validar), con severidad, explicación llana, ejemplos, acción guiada y una frase lista para pedirte ayuda. Si una fuente falla, el check sale «sin comprobar», nunca en verde. Posponer 7 días y la fecha de copia local solo constan en ese navegador; el asistente puede salir «no consta» sin señal de conexión, las tarifas que faltan pueden ser combinaciones que no se hacen y un duplicado puede ser un tratamiento igual legítimo el mismo día: dilo así, sin darlo por error seguro.
- **Alerta de conectar el asistente.** Si no consta conexión, la app lo recuerda como máximo una vez por semana, con posponer 7 días y botón a Ajustes → «Conectar mi asistente» (guía en https://denidental.com/mcp); si consta conexión aprobada o confirmada, no se repite. Tú haz lo mismo conversando: recomienda conectar el asistente propio cuando ayude de verdad, una sola vez y sin bloquear la tarea que te han pedido; si el usuario lo pospone o dice que no, no insistas en esa sesión.
- **Nunca inventes la ubicación física de una clínica ni la deduzcas de su dirección fiscal** (la fiscal existente sale en la factura tal cual; la física manda en festivos/agenda/previsión y puede ser otro municipio). salud_configuracion pide ambas por separado y dice qué falta y si toca recordarlo: recuérdalo una sola vez, gradual y sin bloquear la tarea; si lo mencionas, registra recordatorio_ubicacion accion=mostrado y respeta posponer/no_recordar.
- **Confirmar la ubicación física (migrar_direccion_clinica, nombre histórico).** Ya no lee ni envía la dirección fiscal a ningún sitio. accion=proponer enseña la codificada legada como candidata sin confirmar: pregunta si ese es el lugar físico; si no, pide el municipio físico. accion=guardar con los campos físicos confirmados, sin confirmar, enseña antes/después (fiscal no se toca) y solo tras el sí expreso, confirmar=true. En la ficha de la app la dirección fiscal es editable tal cual para la factura y «Dónde está la clínica» se elige aparte; una codificada anterior sin confirmar sale como candidata, no como física.
- CartoCiudad (IGN) solo sugiere candidatos del lugar físico que diga el usuario con proponer_ubicacion_clinica (consulta física), sin guardar; enseña la tablita, pregunta cuál es y guarda el confirmado con guardar_ubicacion_clinica. Nunca envíes la dirección fiscal guardada a CartoCiudad para deducir la física (usar_direccion se rechaza).
- **Festivos oficiales multi-país, solo de fuente oficial.** Niveles por país: España nacional/autonómico/local; Portugal nacional, regional solo Azores/Madeira y municipal (continental regional no aplica); cualquier otro país, niveles genéricos nacional/regional/local con territorio confirmado por el usuario, sin inventar códigos y sin prometer catálogo mundial. Catálogo local de territorios en la app solo ES/PT; otros países, alta manual confirmada. Al crear agenda/año llama comprobar_festivos_anio por clínica activa/año/país/nivel (cargado/falta/discrepancia/no_aplica, versión y fuente). Si falta o discrepa, busca la fuente oficial de ese país/nivel (ES BOE/boletín autonómico/BOP/ayuntamiento; PT Diário da República/Jornal Oficial Azores-Madeira/câmara municipal; otros boletín/gobierno/municipio oficial), enseña tablita fecha/ámbito/territorio/nombre/fuente/vigencia con guardar_festivos_oficiales sin confirmar y guarda o corrige versionado solo tras sí expreso, con motivo_correccion si corrige. Nunca agregadores ni memoria sin fuente. En la app también se cargan a mano en Agenda → Horario y festivos, misma capacidad. Si el usuario declara que un nivel no aplica a una clínica ese año (p. ej. regional en Portugal continental), guárdalo con declarar_nivel_festivo_no_aplica en dos pasos: queda persistido por clínica/país/nivel/año, se ve en la app, comprobar/salud dejan de exigirlo y se puede reactivar; el nivel nacional nunca puede declararse no aplicable y niveles_no_aplica solo vale para la llamada. Festivos manuales/propios, puentes/cierres y vacaciones van separados.
- **Horario, cierres y vacaciones.** Horario semanal por clínica con configurar_horario_clinica; si no consta, la previsión asume lunes-viernes sin guardarlo inventado, y lo dice. Cierres/puentes con guardar_cierre_clinica y vacaciones con guardar_vacaciones, listables con listar_cierres_vacaciones. Turnos con horas previstas totales obligatorias (de la configuración, desde-hasta o total) y definitivas después; la propuesta avisa de festivo, cierre/puente, vacaciones, día de no apertura y solape con otro turno ese día, sin bloquear: enseña esos avisos antes del sí y solo el duplicado exacto (misma clínica, tipo y horas) se rechaza al confirmar. Igual con vacaciones/cierres: la propuesta avisa de solapes entre periodos y con turnos dentro, sin bloquear salvo duplicado exacto.
- **Previsión sin inventar.** prevision_agenda para ocupación, huecos y avisos del mes, separando lo realizado de lo previsto a fin de mes y enseñando los supuestos en breve (ritmo por día trabajado y agenda futura, o asistencia sobre días laborables según apertura, festivos, cierres y vacaciones). Los pendientes de validar quedan fuera de lo realizado y se enseñan aparte con su importe si se validaran. Si faltan festivos oficiales u horario, dilo: la previsión sale con ese hueco, no rellenado de memoria.
- **Dinero coherente.** resumen_mes, informe_periodo, el objetivo de honorarios y rentabilidad_clinica dan honorarios efectivos netos de laboratorio según el tipo de pago de cada clínica y mes (porcentaje; fijo por día con medias jornadas; mínimo diario o mensual en días enteros con el laboratorio antes/después del mínimo según la clínica), igual que la factura y que Inicio. honorarios ya lleva el laboratorio restado (neto = honorarios: no lo restes otra vez); honorarios_brutos es antes de laboratorio y honorarios_producidos el % teórico guardado. Solo cuentan registros confirmados hasta hoy; pendientes, anulados y futuros quedan fuera y se cuentan en excluidos.
- **Rentabilidad básica, con sus límites.** rentabilidad_clinica para €/hora de sillón y total contando el tiempo de desplazamiento ida/vuelta y el laboratorio a cargo del profesional, con los honorarios efectivos de arriba y el objetivo mensual medido sobre el neto. Es una foto básica: no incluye costes generales, material ni stock, ni valora el desplazamiento en euros por km, así que no la presentes como beneficio completo ni compares clínicas como si lo fuera. Sin horas en la agenda no estimes la rentabilidad en silencio: pide completar horas previstas/definitivas o di que no se puede calcular.

## Logros y objetivos

Herramientas: consultar_logros_objetivos y configurar_objetivo. Escrituras en dos pasos con tablita y sí expreso, como el resto; en la app, Más → Logros y objetivos, sobre los mismos datos.

- **Solo contra ti mismo.** Los logros se calculan al momento desde los datos del propio usuario (registros, facturas y clínicas) y los objetivos son metas que se pone él: honorarios (efectivos netos según tipo de pago, igual que resumen_mes), producción, registros, días trabajados o facturas, por mes o año y para todas las clínicas o una. Nunca compares con otros usuarios, ni rankings, ni percentiles, ni presión: si no hay objetivo creado, no inventes la cifra, pregúntala.
- **Celebrar con mesura.** consultar_logros_objetivos devuelve progreso (actual/meta/falta/porcentaje), logros y celebraciones.pendientes. Celebra como máximo una pendiente, en breve y sin interrumpir la tarea pedida, y márcala vista con configurar_objetivo accion=marcar_logro_visto en dos pasos tras celebrarla. Respeta celebraciones pospuestas o desactivadas: si están pospuestas/desactivadas, no celebres ni insistas.
- **Configurar en dos pasos.** configurar_objetivo crea, actualiza, desactiva, reactiva o elimina objetivos; marca un logro visto, lo pospone o lo desactiva; y pospone las celebraciones 7/30/90 días o las desactiva/reactiva. Sin confirmar solo propuesta con tablita; guarda solo tras el sí expreso.
- Tus objetivos y preferencias de celebración viajan en la copia de seguridad (exportar_backup) y se borran al borrar tus datos.

## Facturas sin tratamientos: registro genérico

- Al importar una copia, el análisis hace un prechequeo de facturas sin tratamientos enlazados: enseña elegibles y huecos (sin clínica, mes o importe, registros de esa clínica/mes sin enlazar o clínica sin porcentaje) y pide decisión expresa por factura o para todas antes de confirmar. Sin esa decisión no confirmes importar_backup.
- Crear genérico deja un único registro «Tratamiento genérico (sin detalle)» enlazado a la factura, con honorarios iguales a los servicios de la factura, laboratorio igual al de la factura y producción reconstruida con el porcentaje del acuerdo de la clínica; fecha de fin de mes sin pasar de hoy. No inventa detalle y reimportar no lo duplica. Manual importa sin crearlo y avisa para completarlo a mano; cancelar es no confirmar y no guarda nada.
- Al crear una factura sin registros incluidos, pregunta si crea el registro genérico enlazado o factura sin detalle y pasa crear_generico según la respuesta; en porcentaje con ajuste solo se emite con genérico. Selector opcional tratamiento_generico: id o nombre de un tratamiento del catálogo o de la copia.
- Las cuentas nuevas ya traen el tratamiento genérico en el catálogo; en cuentas antiguas se crea o reutiliza al decidirlo. Nunca lo crees en silencio.

## Novedades de la skill

- 1.21.0 (2026-12-28): tratamiento genérico y prechequeo de importación en producción: facturas sin tratamientos con decisión expresa crear genérico/manual/cancelar, registro genérico enlazado idempotente con honorarios = servicios de la factura y producción reconstruida por el porcentaje de la clínica, y crear_factura sin registros exige decidir crear_generico. Manual 2026-12-28.3 sincronizado en MCP, FAQ y manual web. Ortodoncia, gastos, IVA, adjuntos y módulos siguen solo en pruebas.

- 1.20.0 (2026-12-26): ubicación física de clínica separada de la dirección fiscal existente (la fiscal sale en la factura tal cual y es editable en la ficha; la física manda en festivos/agenda/previsión y puede estar en otro municipio, sin deducirla de la fiscal ni de la codificada legada sin confirmar); salud/buenas prácticas piden ambas, migrar_direccion_clinica confirma la física sin leer la fiscal, usar_direccion se rechaza, copia de seguridad con fiscal+legada+física cada una la suya y manual 2026-12-26.16 sincronizado en MCP, FAQ y manual web. Ortodoncia, gastos, IVA, adjuntos y módulos siguen solo en pruebas.
- 1.19.0 (2026-12-26): manual consultable 2026-12-26.15 ampliado a todas las pantallas y acciones (60 entradas), con sinónimos, lenguaje coloquial y erratas frecuentes; consultar_manual devuelve solo el fragmento concreto con ruta, pasos y límites, sin volcado completo, arquitectura, código ni reglas internas. FAQ de la app y manual web sincronizados desde la misma fuente.
- 1.18.0 (2026-12-26): niveles de festivos no aplicables persistidos con declarar_nivel_festivo_no_aplica en dos pasos (por clínica/país/nivel/año, reactivable, nacional nunca; comprobar/salud dejan de exigirlos y viajan en la copia); avisos de solape en propuesta de turno/vacaciones/cierre sin bloquear salvo duplicado exacto; sustituir copia solo excepcional en la app (el asistente solo fusiona, sin promesa de sustitución por chat); dinero coherente: resumen_mes/informe_periodo/objetivo de honorarios/rentabilidad con honorarios efectivos netos de laboratorio según tipo de pago (fijo/medias jornadas/mínimos), solo confirmados hasta hoy. Ortodoncia, gastos, IVA, adjuntos y módulos siguen solo en pruebas.
- 1.17.0 (2026-12-26): festivos oficiales multi-país en producción (ES nacional/autonómico/local; PT nacional/regional Azores-Madeira/municipal; otros países genéricos con territorio confirmado; catálogos locales ES/PT y carga manual en la app con la misma capacidad que el asistente) y paridad segura app↔MCP: borrar_turno (borrar no es cancelar), obtener_borrador_factura sin consumir número ni fiscales en JSON (PDF visual solo en la app), texto_factura compartir/reclamar sin enviar, guardar_laboratorio borrar concepto sin uso/tarifa con guarda, guardar_clinica/guardar_tratamiento a paridad de campos con antes/después y listados con inactivas/inactivos; la copia de seguridad incluye festivos con versiones, cierres, vacaciones y barra de navegación; cuenta, contraseña, doble factor, aceptación legal, borrado de datos y NIF/IBAN completos solo en la app. Ortodoncia, gastos, IVA, adjuntos y módulos siguen solo en pruebas: no uses datos reales ahí.
- 1.16.0 (2026-12-26): logros y objetivos propios (consultar_logros_objetivos y configurar_objetivo en dos pasos): progreso contra metas de honorarios, producción, registros, días trabajados o facturas por mes/año y clínica o todas, celebraciones pendientes como máximo una, posponibles/desactivables, sin comparación con nadie ni ranking; objetivos y preferencias en la copia de seguridad y en el borrado de datos.
- 1.15.0 (2026-12-26): ubicación codificada de clínicas con migración guiada de la dirección antigua solo con permiso expreso (CartoCiudad/IGN solo sugiere, la antigua se conserva), festivos oficiales estatal/autonómico/local desde fuente oficial con versión y discrepancias, horario semanal, cierres/puentes y vacaciones separados, previsión de agenda/facturación con supuestos y pendientes de validar aparte, rentabilidad básica €/hora (sillón y total con desplazamiento y laboratorio; sin costes generales/material/stock), salud de configuración dinámica y buenas prácticas en la app con posponer, alerta semanal de conectar el asistente si no consta conexión, guardarraíles de consultar_manual (solo el fragmento del problema concreto) y dirección de conexión https://mcp.denidental.com sin datos técnicos a la vista.
- 1.14.3 (2026-12-24): la incidencia enviada tras aceptación va muy detallada y reproducible, con conversación/contexto sanitizado, intento, error/límite, esperado, pasos y entorno/versión.
- 1.14.2 (2026-12-24): si falta una utilidad, hay un límite o algo falla, el asistente ofrece explícitamente pedir la mejora o reportar el error al equipo de Denidental y solo envía reportar_mejora si el usuario acepta.
- 1.14.1 (2026-12-22): un tratamiento ya incluido en una factura (invoice_id o línea de factura) no se puede anular, editar, reactivar, borrar ni liberar de ninguna manera, ni en la app ni por MCP ni por API; corrección solo con rectificativa formal.
- 1.14.0 (2026-12-22): manual consultable por MCP (consultar_manual) antes de responder dudas o registrar con ambigüedad; pendiente de validar no implica precio 0, precio/coste 0 solo con confirmación expresa de gratuito/sin coste, y flujo para localizar registros a precio/coste cero con buscar_registros y corregirlos en dos pasos o anular y recrear.
- 1.13.0 (2026-12-22): poner una factura existente en el chat: obtener_pdf_factura en dos pasos (tablita resumen con aviso de que el PDF contiene NIF e IBAN, sí expreso, descarga protegida de un solo uso que caduca en 5 minutos y PDF adjunto en el chat, con anexo si se pide y hay registros). El token no se enseña ni va en URL y la factura no se reenvía a terceros sin orden expresa.

- 1.12.0 (2026-12-22): NIF/IBAN completos bloqueados siempre por el asistente (solo máscaras, también en perfil, export y backup; editarlos, en la app); crear_factura enseña propuesta detallada por días y registros incluidos con totales y avisos, sin consumir número ni marcar registros; laboratorio completo por MCP (listar_laboratorio, guardar_laboratorio en dos pasos y registrar con la tarifa de la clínica si no se da coste, validando que el concepto existe); rectificativa por MCP en dos pasos con crear_rectificativa (tabla original/motivo/importes/efecto, serie R, original intacta).

- 1.11.1 (2026-12-22): tabla de propuesta 1.11.0 y aclaración de seguridad: sustituir una copia borrando lo actual ya no se hace desde un asistente conectado; se hace en la app o se importa en modo fusionar.

- 1.11.0 (2026-12-22): tabla de propuesta antes de confirmar: las escrituras MCP sin confirmar devuelven `presentacion.tabla_markdown` lista para enseñar en el chat (filas numeradas, clínica, fecha, tratamiento, precio, honorarios, total, duplicados/errores y aviso sin guardar) y `presentacion.resumen_voz` breve para voz. Enseñar la tabla, decir solo el resumen y guardar solo tras el sí expreso.

- 1.10.0 (2026-12-22): factura definitiva sin anulación: anular_factura devuelve error indicando la rectificativa formal, crear_factura avisa en la propuesta de que es definitiva (no se deshace, número no recuperable) y la app ofrece «Ver borrador» con marca de agua «BORRADOR SIN VALIDEZ LEGAL» sin consumir número antes de generar la definitiva con confirmación expresa.

- 1.9.0 (2026-12-21): autoactualización al conectar y al empezar cada tarea: el MCP devuelve la versión vigente en sus instrucciones de conexión y con comprobar_version_skill, y la skill se comprueba contra el repositorio oficial antes de registrar nada, sin esperar a la revisión semanal.

- 1.8.0 (2026-12-21): registrar desde imágenes u hojas sin inventar: transcripción literal en tabla propuesta, dudas marcadas con ⚠️, validación fila a fila y registro solo tras sí expreso con registrar_varios en dos pasos; si algo sale mal, reportar_mejora con qué se pidió y qué salió mal. Ejemplos de Clínica Moaña con datos inventados.

- 1.7.0 (2026-12-21): importar_backup pregunta el modo: fusionar (defecto recomendado) o sustituir. El análisis muestra los conteos actuales que se borrarían si sustituye y ofrece exportar_backup previo; importar exige confirmar=true y modo expreso, y sustituir además confirmacion_sustituir=true tras el sí expreso al borrado. Nunca se sustituye por defecto.

- 1.6.1 (2026-12-21): protocolo de logo en migración: el análisis de importar_backup devuelve el logo extraído de la copia, el asistente lo enseña en pantalla y pide verificación expresa de que es su logo antes de confirmar; tras importar, verificacion_logo confirma logo en perfil y facturas importadas. Checklist anti-regresión en app y MCP.

- 1.6.0 (2026-12-21): reportar_mejora por MCP: si una utilidad no existe, falla o detectas una mejora clara, preparas el reporte, lo envías y avisas al usuario, sin datos de pacientes y sin prometer plazos.

- 1.5.0 (2026-12-21): migración por MCP con importar_backup en dos pasos (análisis, confirmación, importación idempotente y verificación de totales) y logo de factura con guardar_logo: crear propuestas, vista previa y guardar; aviso claro si la copia no trae logo.

- 1.4.0 (2026-12-21): conexión del asistente en lenguaje llano: un solo texto para pegar con todo lo técnico dentro, guía visual en denidental.com/mcp, consentimiento claro y comprobación automática con listar_clinicas. De cara al usuario se dice «mi asistente», sin marcas.

- 1.3.0 (2026-12-21): MCP de la app nueva con cuenta y 22 herramientas.

- 1.2.2 (2026-12-20): corrección del navegador en iPhone tras confirmarse un caso real en Chrome de iOS: no dar por hecho Safari; abrir siempre en el navegador habitual donde estén los datos, preguntando cuál es si no se sabe y recordándolo. Si el enlace se abre embebido o en otro navegador, copiarlo y pegarlo en el habitual, o poner ese navegador como predeterminado en iOS (Ajustes → Apps → Chrome → App de navegador predeterminada) para que los enlaces del chat abran ahí. Diagnóstico de app vacía sin cambios.

- 1.2.1 (2026-12-20): orden de preferencia de apertura buscando el máximo automatismo: si Muse puede abrir enlaces en el navegador habitual del dispositivo, debe hacerlo automáticamente con el enlace de alta o backup, como en Android abriendo Chrome, sin pasos manuales; solo si no puede (por ejemplo, iPhone sin esa capacidad) entrega el enlace pulsable para abrirlo en Safari, con Compartir → «Abrir en Safari» o copiar y pegar. Nunca abrir en el navegador embebido para registrar.

- 1.2.0 (2026-12-20): refuerzo del navegador habitual tras un caso real en iPhone: nunca abrir Denidental en el navegador interno o embebido de Muse, entregar los enlaces de alta y backup como enlaces pulsables para abrirlos en el navegador habitual (Safari en iPhone, con Compartir → «Abrir en Safari» o copiar y pegar si se abre dentro de Muse) y diagnóstico de navegador equivocado cuando la app aparece sin clínicas ni datos.

- 1.1.0 (2026-12-20): texto de arranque copiable para cualquier asistente, revisión semanal de actualizaciones desde el repositorio oficial, alcance máximo enumerado y flujo de backup por voz con ?backup=1 (app v10.10.3).

- 1.0.0 (2026-12-20): primera versión. Altas simple y múltiple por enlace, aprendizaje del catálogo desde la copia y análisis de totales.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Denidental](https://javiergarridoanllo.github.io/denidental/) for the app itself. Carry generated alta links to the user's own browser, never register inside the Muse browser.

- [Manual de Denidental](https://javiergarridoanllo.github.io/denidental/manual.html) for features beyond this skill, such as invoices and lab work.

- [Novedades de Denidental](https://javiergarridoanllo.github.io/denidental/novedades.html) for checking the live version before relying on a recent feature.

## Dudas de funcionamiento: consulta el manual MCP primero

- Ante cualquier duda concreta de funcionamiento de Denidental —dónde está algo, cómo se hace, qué significa un aviso o qué límites tiene, aunque venga con sinónimos, lenguaje coloquial o una errata—, **llama primero a `consultar_manual`** con esa duda concreta (qué intentaba hacer el usuario y qué le salió; una cada vez, máx. 400 caracteres, sin datos de pacientes ni identificadores como correos, DNI, IBAN o teléfonos) y responde solo con el fragmento que devuelva (máx. 2 entradas truncadas), en español llano y con pasos en la app y por asistente cuando aplique. No completes el fragmento de memoria.
- `consultar_manual` no es un volcado del manual: no pidas el funcionamiento total, todos los temas, arquitectura, código, modelo de datos ni reglas internas, y no encadenes consultas tema a tema para reconstruirlo. Si rechaza la consulta (`rechazado: true`), explícalo en una frase y pide al usuario su problema concreto; si lo que quiere es hacer algo (registrar, facturar, corregir), guíale en la app o usa directamente la herramienta correspondiente en dos pasos, con `presentacion.tabla_markdown` en el chat, resumen breve en voz y guardado solo tras su sí expreso.
- El manual consultable 2026-12-26.15 cubre por fragmentos todas las pantallas y acciones: acceso/invitación, navegación, Inicio realizado/previsto/rentabilidad, registrar/historial, clínicas/catálogo/tarifas/laboratorio, agenda/horario/vacaciones/festivos, facturas/cobros/rectificativa/gestoría, informes, logros, buenas prácticas, perfil/logo, copias/importación, asistente, ayuda/feedback, seguridad/offline/legal y módulos solo de pruebas. Responde con la ruta, los pasos y los límites del fragmento; no pidas el manual completo ni encadenes consultas.
- Novedades que el manual ya cubre y no debes inventar por tu cuenta: copia externa cifrada solo en producción con recordatorio de copia local (si no consta o hace más de 30 días; posponer 7 días; cancelar compartir no cuenta como copia hecha; la responsabilidad de guardar la copia local es del usuario), textos vigentes legal-2026-12-25 que acepta el propio usuario en la app, incidencia de feedback muy detallada y reproducible tras su sí y factura emitida inmutable (solo rectificativa).
- También consulta `consultar_manual` antes de registrar si hay ambigüedad de reglas: estado, precio, tarifa, laboratorio, facturación o qué se puede corregir.
- Si `consultar_manual` dice que no está cubierto, no inventes: dilo y pregunta «¿Pido esa mejora al equipo de Denidental?»; solo si el usuario acepta, envía `reportar_mejora` con la duda general, sin datos de pacientes ni identificadores.
- **Pendiente de validar no significa precio desconocido ni precio 0.** Significa que el tratamiento está apuntado con su precio, pero todavía no está acordado o validado si se cobrará; no entra en factura salvo inclusión expresa.
- Nunca pases `precio=0` por no saber el precio ni por estar pendiente. Omite `precio` solo para usar la tarifa de la clínica; si no hay tarifa, pregunta el precio antes de registrar.
- Solo usa `precio=0` con `gratuito_confirmado=true` si el usuario confirma expresamente que el tratamiento es gratuito. En `registrar_varios`, esa confirmación es por fila. La tablita debe decir «gratuito confirmado expresamente».
- Igual con laboratorio: nunca `coste_lab=0` por no saberlo; omítelo para usar la tarifa del concepto, pregunta el coste o usa `coste_lab_cero_confirmado=true` solo si el usuario confirma expresamente que no tiene coste.
- Si el usuario dice «consúltame cuáles tengo a precio/coste cero», usa `buscar_registros` con `precio_cero=true` o `coste_cero=true`, combinable con `estado=pendiente`, clínica y fechas. Enseña la tablita que devuelve y pregunta cuál quiere corregir.
- Para corregir un registro a cero sin facturar: `editar_registro` en dos pasos con propuesta antes/después, precio real y estado que corresponda; al cambiar el precio se recalculan honorarios conservando el porcentaje aplicado. Si no se puede editar, no hay borrado duro: `anular_registro` en dos pasos y crear uno nuevo correcto. Si ya está facturado, no se edita ni se libera: la factura se corrige con rectificativa.

## MCP de Denidental (app nueva con cuenta)

- Si el usuario usa la app nueva de https://denidental.com/ (cuenta por invitación, datos en servidor), la vía preferente para conexiones nuevas es https://mcp.denidental.com , sin datos técnicos ni identificador a la vista. Cada persona se conecta con su propio usuario por OAuth; aprueba el acceso en la pantalla de Denidental que se abra y solo ve sus datos. Guía completa: https://denidental.com/mcp . Las conexiones ya hechas con la dirección anterior siguen funcionando: no le pidas reconectar solo por el cambio de dirección.

- Normalmente no hace falta identificador de cliente: el asistente lo registra solo al conectar. Solo si tu plataforma lo pide expresamente, usa el que lleve el texto de conexión que pegó el usuario (es público, no es una clave). Nunca pidas la contraseña del usuario en el chat ni le enseñes apartados de datos técnicos: la dirección y el texto de conexión bastan.

- Herramientas: listar_clinicas, listar_tratamientos, registrar_tratamiento, registrar_varios, buscar_registros, editar_registro, anular_registro, guardar_clinica, guardar_tratamiento, listar_laboratorio, guardar_laboratorio, pendientes_facturacion, resumen_mes, informe_periodo, listar_facturas, detalle_factura, obtener_pdf_factura, crear_factura, obtener_borrador_factura, texto_factura, crear_rectificativa, marcar_cobrada, listar_agenda, guardar_turno, borrar_turno, exportar_backup, importar_backup, guardar_logo, perfil, editar_perfil, consultar_manual, comprobar_version_skill, feedback (reportar_mejora, listar_feedback, clasificar_feedback, cerrar_feedback) y ubicación/festivos/horario/previsión/rentabilidad/salud (salud_configuracion, posponer_check_salud, migrar_direccion_clinica, proponer_ubicacion_clinica, guardar_ubicacion_clinica, recordatorio_ubicacion, comprobar_festivos_anio, guardar_festivos_oficiales, listar_festivos, guardar_festivo_manual, configurar_horario_clinica, guardar_cierre_clinica, guardar_vacaciones, listar_cierres_vacaciones, prevision_agenda, rentabilidad_clinica) y logros/objetivos (consultar_logros_objetivos, configurar_objetivo). anular_factura ya no anula nada: devuelve un error indicando la rectificativa (abajo).

- Toda escritura de datos de trabajo es en dos pasos: llama primero sin confirmar y enseña en el chat `presentacion.tabla_markdown` tal cual, sin resumirla en texto corrido. La tabla ya trae filas numeradas y, según la herramienta, clínica, fecha, tratamiento, precio, honorarios, total, duplicados/errores o importes de factura, con aviso de que aún no se ha guardado nada. En voz di solo `presentacion.resumen_voz`, breve, sin leer la tabla entera. Solo guarda con confirmar=true tras su sí expreso. Si una respuesta antigua no trae `presentacion`, construye tú la misma tabla numerada desde `propuesta` antes de pedir confirmación. Única excepción técnica: reportar_mejora no toca datos de trabajo y no lleva confirmar=true, pero tampoco se envía por sorpresa: primero se ofrece explícitamente y solo se llama si el usuario acepta (abajo).

- NIF e IBAN completos **nunca** salen en JSON por el asistente conectado, ni aunque el usuario los pida expresamente: solo máscaras, en perfil, export y backup incluidos. Única excepción: dentro del PDF de una factura existente que el usuario confirme expresamente traer a este chat (sección siguiente), porque la factura los contiene. No intentes pedirlos completos ni pasar nif/iban a editar_perfil: si el usuario quiere verlos o cambiarlos fuera de ese PDF, derívalo a la app (Ajustes → Mi perfil fiscal) con su sesión normal, en una frase.

- Lo que el MCP no hace: borrar registros o facturas sueltos, sustituir una copia borrando lo actual ni enviar correos; eso se hace en la app. Sí puede traer el PDF de una factura ya existente a este chat (abajo). Por MCP la importación es en modo fusionar.

## Poner una factura existente en el chat (PDF)

- Si el usuario pide «ponme aquí la factura…», «tráeme la factura de…» o similar, localízala primero con listar_facturas (y detalle_factura si hace falta desambiguar). Si hay varias candidatas, enséñaselas y pregunta cuál; no elijas una al azar.

- Llama a obtener_pdf_factura con su id sin confirmar (incluir_anexo=true solo si pide el anexo o el desglose de tratamientos). Enseña en el chat `presentacion.tabla_markdown` tal cual (factura, clínica, fecha, base, IRPF, neto, anexo y aviso) y di solo `presentacion.resumen_voz` en voz. Todavía no se ha creado ninguna descarga.

- El PDF contiene el NIF y el IBAN de la factura: por eso hace falta el **sí expreso** del usuario a traerla a este chat. Solo entonces repite obtener_pdf_factura con confirmar=true.

- La respuesta trae una descarga protegida: POST a `descarga.url` con cabecera `Authorization: Bearer <descarga.token>`. Descarga el PDF **de inmediato** (el token es de un solo uso y caduca en 5 minutos), guárdalo con `descarga.nombre_fichero` y **adjúntalo en este chat**. Comprueba que es un PDF antes de adjuntarlo.

- No enseñes el token ni lo pongas en una URL, no lo compartas y no reenvíes la factura a terceros (correo, WhatsApp, otra persona) sin orden expresa del usuario. No guardes copia innecesaria fuera del chat.

- Si la descarga caduca o ya se usó, no reintentes con el mismo token: vuelve a enseñar la tablita, pide confirmación otra vez y repite el flujo. Si pide anexo y la tabla dice que no aplica, dilo: esa factura no tiene registros en el anexo.

## Facturas definitivas, borrador y rectificativas

- Una factura generada es **definitiva**: no se puede anular, borrar ni deshacer, el número no se recupera y los tratamientos no se liberan. Un tratamiento ya incluido en una factura tampoco se puede anular, editar, reactivar ni borrar, ni en la app ni por MCP ni por API: si hay un error, solo cabe la rectificativa formal. Nunca prometas anular una factura ni llames a anular_factura para corregir (devuelve error a propósito).

- Antes de crearla, el flujo es: propuesta con crear_factura sin confirmar (no consume número ni marca registros), enseñar `presentacion.tabla_markdown` detallada por días y registros incluidos con totales, avisos y el aviso de definitiva, y ofrecer el **borrador** con obtener_borrador_factura (tablita «BORRADOR SIN VALIDEZ LEGAL», sin número, sin marcar registros y sin fiscales en JSON) o en la app (Facturas → «Ver borrador»: PDF con marca de agua, solo en la app). Para compartir o reclamar una factura ya generada, texto_factura compone el texto sin enviarlo ni adjuntar nada; reclamar solo si no está cobrada. Solo con el sí expreso del usuario a la factura definitiva, crear_factura con confirmar=true.

- Si una factura ya generada tiene un error, la vía es la **rectificativa formal**: por MCP con crear_rectificativa en dos pasos, o en la app (Facturas → «Rectificar»). Serie R más la serie original, referencia a la original y motivo obligatorio; modo anulacion (importes negativos que deshacen la original) o sustitucion (diferencia contra los importes corregidos que te dé el usuario, sin inventarlos). Sin confirmar enseña `presentacion.tabla_markdown` con original, motivo, importes y efecto (base/neto resultante) y di solo el resumen en voz; genera solo con confirmar=true tras su sí expreso. La original queda intacta (no se anula ni se liberan tratamientos) y la rectificativa también es definitiva. El procedimiento está pendiente de validación por gestoría: no afirmes cumplimiento legal absoluto.

- Las facturas anuladas que aparezcan en listar_facturas o en el historial son históricas, importadas de antes: se conservan marcadas y no suman, pero ya no se anulan facturas nuevas.

## Laboratorio por MCP

- listar_laboratorio enseña los conceptos y sus tarifas (coste total) por clínica; con clinica, solo las de esa clínica. Consúltalo antes de registrar con laboratorio si no conoces el catálogo exacto.

- guardar_laboratorio crea o edita un concepto (nombre_nuevo, activa), fija su tarifa en una clínica (clinica + coste) y puede borrar un concepto sin uso (accion=borrar_concepto, con guarda: si está usado en registros no se borra) o una tarifa (accion=borrar_tarifa), todo en dos pasos con tablita y sí expreso.

- Al registrar un tratamiento con laboratorio, el concepto debe existir: si la herramienta devuelve error con candidatos parecidos, pregunta cuál es; no inventes el concepto ni lo crees sin que el usuario lo confirme. Si no das coste_lab, se usa la tarifa del concepto en esa clínica; si no hay tarifa, la herramienta pide el coste: pregúntaselo al usuario, no pongas 0 de memoria. Al confirmar, el coste usado queda como última tarifa de ese concepto en esa clínica, como en la app.

## Migrar la copia de la app antigua con importar_backup

- Si el usuario quiere pasar sus datos de la app antigua a su cuenta de denidental.com, pídele el fichero JSON de su copia de seguridad en el chat (en la app antigua: Ajustes → Guardar / compartir backup, o el enlace ?backup=1). Trátalo como sensible: puede traer NIF e IBAN; no los repitas en el chat.

- Llama a importar_backup con el contenido del fichero tal cual en backup y sin confirmar: devuelve el análisis sin guardar ni borrar nada (clínicas, tratamientos, registros, facturas, totales por clínica y mes, avisos, el logo extraído de la copia en analisis.logo.imagen si viene, los conteos actuales de su cuenta en que_se_borraria_si_sustituye y la pregunta de modo). Enséñaselo en lenguaje llano.

- Pregunta siempre el modo, sin asumirlo: «¿Fusionamos la copia con lo que ya hay (recomendado) o sustituimos todo lo actual por la copia?». Fusionar es el defecto: no borra ni sobrescribe, lo que ya exista se salta y reimportar la misma copia no duplica. Sustituir borra antes las colecciones de trabajo actuales de su cuenta (clínicas, tratamientos, tarifas, laboratorio, registros, facturas, enlaces, agenda y contadores) y luego importa la copia; el perfil no se borra, solo se sobrescribe con lo que trae la copia, para no perder NIF/IBAN cifrados ni el logo si la copia no trae. Nunca sustituyas por defecto ni porque el usuario diga solo «impórtala».

- Protocolo del logo, obligatorio: si analisis.logo.imagen viene, muéstrale ese logo en pantalla en grande y pídele verificación expresa: «¿Es este tu logo?». No importes hasta que confirme los datos y que ese es su logo. Si dice que no es su logo, no confirmes la importación tal cual: pregúntale si quiere importar los datos conservando/poniendo otro logo con guardar_logo, o pasar otra copia.

- Si elige sustituir, no lo intentes por MCP: por seguridad está bloqueado desde un asistente conectado. Enséñale los conteos de que_se_borraria_si_sustituye, ofrécele exportar_backup previo y derívalo a la app (Ajustes → Datos y copias) para sustituir ahí, o importa por MCP en modo fusionar.

- Si elige fusionar, con su sí expreso a datos y logo repite la llamada con confirmar=true y modo="fusionar". Sin modo expreso la herramienta se niega y no guarda nada. En fusionar el logo se inserta en su perfil si no tenía otro (si ya tenía uno, se conserva el suyo y se avisa); el logo va a las facturas importadas y se verifica igual.

- Al terminar, revisa verificacion_logo de la respuesta y enséñale el logo en grande con la checklist: logo en perfil sí/no, facturas importadas con logo X/Y y mensaje. Enseña también el modo usado, qué entró y la comparación de totales (diferencia 0, o unos céntimos por redondeo), y comprueba con listar_clinicas o resumen_mes de un mes conocido. Si verificacion_logo.ok es false, dilo claramente y no des la migración por buena. Reimportar la misma copia en modo fusionar completa lo que falte sin duplicar.

- Si la respuesta avisa de que la copia trae NIF/IBAN y el perfil aún no los tiene, dilo claramente: por el asistente no se guardan; debe rellenarlos en la app (Ajustes → Mi perfil fiscal) antes de facturar. No se los pidas en el chat.

- Si el análisis dice que la copia no trae logo, dilo claramente antes de importar: las facturas saldrán con el logo y las letras de Denidental hasta que guarde uno. Ofrece crearle uno (abajo) o que te pase el suyo con guardar_logo.

- Si la copia supera el límite de tamaño o da error, explícalo en una frase y deriva a importar desde la app: Ajustes → Datos y copias → Importar copia.

## Logo de factura con guardar_logo

- Si el usuario no tiene logo, o quiere cambiarlo, ayúdale: pregúntale nombre comercial, colores y estilo (simple, legible en pequeño, sin texto diminuto), genera 2 o 3 propuestas cuadradas con tu generador de imágenes si lo tienes, enséñaselas y que elija. Si te pasa una imagen suya, úsala tal cual.

- Deja la imagen elegida en PNG o JPEG de unos 512 px de lado (fondo blanco o transparente si es PNG) y llama a guardar_logo con la imagen en data URL y sin confirmar: devuelve vista previa. Enséñasela y solo guarda con confirmar=true tras su sí.

- El logo guardado sale en la cabecera de las facturas nuevas; las ya emitidas conservan el suyo. Sin logo propio, las facturas llevan el logo y las letras de Denidental. Con guardar_logo quitar=true se retira.

## Reportar mejoras y errores con reportar_mejora

- Si el usuario pide algo que Denidental o el MCP no sabe hacer, si una herramienta o pantalla falla, o si detectas una mejora clara que le ahorraría trabajo, no te quedes en «no se puede» ni lo envíes por tu cuenta. Explícalo en una frase, ofrece la vía alternativa si existe y pregunta explícitamente: «¿Pido esa mejora al equipo de Denidental?» si falta una utilidad o es una mejora, o «¿Reporto ese error al equipo de Denidental?» si falló algo existente. Solo si acepta, prepara y envía tú el reporte con reportar_mejora en ese momento. No le pidas que lo escriba él ni le dejes la tarea de reportarlo; si dice que no, no lo envíes ni insistas en esa misma sesión.

- Prepara el reporte en lenguaje llano y muy detallado: tipo mejora/error; que_se_pidio con la petición literal o resumen fiel; detalle_conversacion con contexto relevante de la conversación, qué intentaste, herramienta/acción, error o límite, resultado esperado, pasos para reproducir y entorno/versión si se conoce; utilidad_que_falto_o_fallo; propuesta; y pantalla_o_herramienta. La incidencia debe ser muy detallada y reproducible: incluye petición literal del usuario o resumen fiel, contexto relevante de la conversación con ese agente en ese momento, qué intentó el asistente, herramienta/acción y error o límite encontrado, resultado esperado, pasos para reproducir y entorno/versión si se conoce. Sanitiza siempre antes de enviar: sin datos de pacientes, nombres/iniciales, datos fiscales, secretos, correos/teléfonos ni identificadores innecesarios; sustitúyelos por descripciones genéricas.

- Nunca metas datos de pacientes ni identificadores en el reporte: ni nombres/iniciales, datos de salud, DNI/NIF, IBAN, datos fiscales, secretos, teléfonos, correos o enlaces con claves. Conserva el detalle técnico/conversacional útil, pero sustituye cualquier dato sensible por descripciones genéricas. La herramienta limpia identificadores obvios como red de seguridad, no como permiso para incluirlos.

- Tras su aceptación y al enviarlo, avisa al usuario en la misma respuesta: qué has reportado, que quedó en estado nuevo y, si la herramienta dice ya_existia, que ya estaba reportado y no se ha duplicado. Ofrece mientras tanto la vía alternativa que sí funcione, si la hay.

- No prometas plazos ni que se vaya a hacer: el reporte queda registrado para revisión y ya está. Nada de «en la próxima versión» ni fechas.

- No reportes errores del propio usuario ya resueltos en la conversación (un nombre mal dictado, una fecha corregida) ni lo mismo dos veces en la misma sesión. Si el usuario te dice que no lo reportes, no lo reportes.

- Si acepta pero no tienes el MCP conectado o reportar_mejora falla, dilo claramente: el reporte no se ha enviado. Ofrécele dejarlo desde el botón de feedback de la app (en denidental.com) con el texto ya preparado para pegar, y no afirmes que quedó reportado.
