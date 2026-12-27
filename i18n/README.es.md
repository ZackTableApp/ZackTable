<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  Un cliente de bases de datos nativo para Mac, pensado para programar con IA.
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Español</strong>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2026.12.27-13/ZackTable-2026.12.27-13-arm64-preview.dmg"><strong>⬇ Descargar la versión de prueba para Mac (.dmg)</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2026.12.27-13">Novedades y SHA-256</a><br>
  <strong>2026.12.27 · Compilación 13</strong> · Apple silicon · macOS 14 o posterior<br>
  <em>Esta versión de prueba lleva una firma ad hoc y no está notarizada por Apple. macOS puede bloquear el primer inicio.</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Proponer una idea</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Hacer una pregunta</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Informar de un error</a>
</p>

En alemán, *zack!* *【tsak】* significa «¡así de rápido!»

Tu asistente de IA dice que el ticket está cerrado. ¿Seguro? Pulsa **⌘P**, escribe unas letras y ¡*zack*! Ahí tienes la tabla. Comprueba el estado y echa un vistazo a las notas. ¿Siguen ahí las dos?

**ZackTable** es una app ligera y nativa para Mac, creada con SwiftUI y AppKit. Pulsa **Nueva conexión** y elige un icono. Con **PostgreSQL** puedes hacer consultas y revisar cambios. **MySQL** permite consultar un servidor y **SQLite** abre un archivo local, ambos en modo de solo lectura. También puedes escribir `pg` y pulsar Intro. La app está disponible en español, inglés, alemán y chino simplificado.

- ⌨️ **¿Era `created_at` o `created_on`?** Mientras escribes, el editor SQL te sugiere tablas y columnas de tu base de datos. Abre otra pestaña para comparar resultados sin perder la primera consulta.
- 🔒 **Revisa los datos antes de conectar.** El icono abre el formulario o el selector de archivos. La conexión con el servidor empieza cuando pulsas **Conectar**. No necesitas una cuenta de ZackTable y la app no recopila estadísticas de uso.
- ✏️ **Edita una fila de PostgreSQL.** Haz doble clic en una celda editable de una tabla con clave primaria. Pulsa **⌘S** para revisar y confirmar los cambios. Las bases de datos remotas empiezan bloqueadas.
- 🧹 **Tu Mac, tus reglas.** Elige **Usar sin guardar** para probar la app o selecciona una carpeta para tu espacio de trabajo de PostgreSQL. Antes de desinstalar, abre **Ajustes → Preparar desinstalación…** y elige qué espacios de trabajo y preferencias quieres borrar.

![ZackTable en vista dividida: a la izquierda, una consulta que combina dos tablas y sus resultados; a la derecha, la tabla orders, todo con datos de ejemplo](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Por qué creé ZackTable

Quería saber adónde iban mis consultas y qué dejaba una app de bases de datos en mi Mac. Con ZackTable puedes comprobar ambas cosas.

**¿Adónde van mis consultas?** Las consultas de PostgreSQL y MySQL van al servidor que elijas, que puede registrarlas. Las de SQLite se ejecutan en tu Mac. ZackTable no me envía tus consultas ni sus resultados.

**¿Qué se queda en mi Mac?** Las sesiones de MySQL y SQLite son temporales. Un espacio de trabajo guardado de PostgreSQL puede contener en texto plano los datos de conexión, el historial SQL si lo activas y un registro de cambios con los valores anteriores y nuevos. Se excluyen el campo de contraseña y las tablas de resultados. Revisa los datos locales en Ajustes antes de compartir archivos. Las copias sincronizadas y de seguridad pueden conservarse.

**Haz la prueba.** Ejecuta `SELECT 6 * 7` en una base de pruebas. Verás `42`. Si activas el historial en un espacio de trabajo guardado de PostgreSQL, encontrarás la consulta allí. Las exportaciones CSV y JSON de MySQL y SQLite incluyen los valores originales sin enmascarar.

## Construyamos ZackTable juntos

💡 **Tu primera aportación puede ser una sola frase.**

Soy desarrollador y vivo en Alemania. Mi asistente de programación con IA sabe escribir en Swift, pero nunca le he oído decir entre suspiros «¿De verdad tengo que hacer clic ahí cinco veces?». Seguro que tú sí lo has dicho. 😉

Lo que más me gusta del código abierto es que cualquiera puede ayudar a dar forma a las herramientas que usa. El código fuente de ZackTable es privado, pero la conversación está abierta a todos.

> «¿Podría hacer clic en el `customer_id` de un pedido e ir directamente a ese cliente?»

[Comparte tu idea](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) en el idioma que prefieras. No hace falta escribir código ni abrir una pull request.

> 🎁 **Si acepto tu propuesta, podrás usar ZackTable gratis de por vida**, con las mismas actualizaciones que quienes compren la app.

Si Apple permite usar códigos promocionales para este programa, te enviaré el tuyo en privado cuando lance ZackTable en el Mac App Store. Antes del lanzamiento te confirmaré cómo recibirás la app.

<details>
<summary><strong>De tu primera propuesta a tu copia gratuita</strong></summary>

1. **Cuéntame qué te hizo perder tiempo.** ¿Qué intentabas hacer? ¿Cómo te gustaría que funcionara? Si alguien ya ha propuesto lo mismo, añade tu ejemplo a ese hilo.
2. **Sigue el hilo.** Si acepto tu propuesta, te responderé allí para contarte qué tengo pensado cambiar. Cuando publique el cambio, volveré al hilo para indicar el número de versión y explicar cómo probarlo.
3. **Consigue la versión completa.** Si recibes un código, [canjéalo en el Mac App Store](https://support.apple.com/es-es/guide/app-store/fir075860b0c/mac) antes de que caduque. No hace falta comprar nada, puntuar la app ni escribir una reseña.

</details>

**No publiques datos privados.** Usa ejemplos ficticios y revisa las capturas de pantalla antes de compartirlas. Omite las contraseñas, las cadenas de conexión, los datos de clientes y los archivos del espacio de trabajo.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡</strong></p>
