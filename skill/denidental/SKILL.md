# Denidental

## Qué es Denidental y dónde viven los datos

- Trata Denidental como la app web de registro de tratamientos dentales por clínica en https://javiergarridoanllo.github.io/denidental/ para profesionales autónomos que facturan a clínicas según un porcentaje y unas tarifas.

- Recuerda que no hay servidor ni cuenta. Los datos viven en el navegador habitual del usuario, en el almacenamiento local de ese navegador y ese dispositivo.

- No abras la app en el navegador interno de Muse para registrar nada. Ese navegador tiene un almacenamiento distinto y crearía un historial separado del real.

- Genera enlaces de alta y deja que el usuario los abra en su navegador habitual y confirme. Esa confirmación manual es parte del diseño, no un paso que debas saltarte.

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

- Recibe la copia como fichero adjunto en el chat y guárdala con su fecha en el workspace. Conserva las anteriores, porque una copia vieja puede ser la única salida tras un error.

- Resume lo que el usuario pida a partir del JSON. Lo habitual es totales por clínica y por mes, desglose por tratamiento y preparación del cierre o la facturación de cada clínica.

- Contrasta los totales con lo que el usuario espera antes de dar un cierre por bueno. Un mes descuadrado suele ser un tratamiento sin anotar o anotado en otra clínica.

- Recuerda al usuario hacer copia periódica, por ejemplo semanal y siempre antes de cambiar de móvil o navegador. Sin servidor, la copia es el único respaldo.

- Avisa siempre antes de restaurar. Restaurar sobrescribe todo el estado actual, no fusiona, y una copia antigua borra los registros recientes.

- Recomienda exportar una copia del estado actual justo antes de restaurar otra. Es la única forma de deshacer una restauración equivocada.

## Flujo conversacional habitual

- Escucha el dictado completo antes de generar nada. «Anótame una pulpotomía y una revisión en Clínica Ejemplo hoy» es un alta múltiple de dos filas en la misma clínica y fecha.

- Resuelve clínica, tratamiento y fecha contra el catálogo aprendido. Si algo no encaja o hay dos opciones parecidas, pregunta en una sola frase.

- Genera el enlace, ábrelo en el móvil del usuario si puedes o mándaselo en el chat, y dile qué va a ver. Revisión con las filas listas y un toque para guardar.

- Confirma después con el usuario que guardó. Hasta que lo diga, el registro no existe, porque el guardado ocurre en su navegador y tú no lo ves.

- Ofrece el siguiente paso natural cuando encaje. Anotar el resto del día, revisar el total del mes o preparar la factura de una clínica.

## Límites honestos

- No entres en los chats de mensajería del usuario ni leas copias enviadas a grupos. El usuario debe pasarte el fichero en tu chat.

- No afirmes que un tratamiento quedó guardado solo por haber generado el enlace. El guardado lo hace el usuario al confirmar en la app.

- Limita esta skill al uso de la app. Publicar cambios de código solo procede si el usuario es dueño del repositorio y da acceso expreso para ello.

- Deriva al manual de la app cuando pregunte por funciones que no cubre esta skill, como facturas rectificativas o laboratorio. Está en https://javiergarridoanllo.github.io/denidental/manual.html

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Websites

- [Denidental](https://javiergarridoanllo.github.io/denidental/) for the app itself. Carry generated alta links to the user's own browser, never register inside the Muse browser.

- [Manual de Denidental](https://javiergarridoanllo.github.io/denidental/manual.html) for features beyond this skill, such as invoices and lab work.

- [Novedades de Denidental](https://javiergarridoanllo.github.io/denidental/novedades.html) for checking the live version before relying on a recent feature.
