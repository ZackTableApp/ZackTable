<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  PostgreSQL · MySQL · SQLite<br>Una app para Mac hecha a mano con SwiftUI y AppKit.
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <a href="README.de.md">Deutsch</a> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.fr.md">Français</a> ·
  <strong>Español</strong>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2027.01.02-16/ZackTable-2027.01.02-16-arm64-preview.dmg"><strong>⬇ Descargar la versión de prueba para Mac (.dmg)</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2027.01.02-16">Novedades y SHA-256</a><br>
  <strong>2027.01.02 · Compilación 16</strong> · Apple silicon · macOS 14 o posterior<br>
  <em>Esta versión de prueba lleva una firma ad hoc y no está notarizada por Apple. macOS puede bloquear el primer inicio.</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Proponer una idea</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Hacer una pregunta</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Informar de un error</a>
</p>

En alemán, *zack!* *【tsak】* significa «¡así de rápido!».

Soy desarrollador independiente y vivo en Alemania. Creé ZackTable para ese momento en que todas las pruebas están en verde y aun así quiero comprobar una última cosa en la base de datos.

> «El ticket #42 está cerrado». Genial. ¿Siguen ahí las dos notas?

Así es como más me gusta depurar. Una pequeña duda, un atajo y dos filas que comprobar. Pulsa **⌘P** para ir a una tabla, selecciona una fila y abre el inspector. Si hay una clave foránea, síguela hasta el registro relacionado.

![ZackTable en vista dividida con una consulta y una tabla de pedidos ficticios](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Pruébalo en tu Mac

Pulsa **Nueva conexión** y elige PostgreSQL, MySQL o un archivo SQLite local. Empieza con una base de datos de prueba. Si solo quieres echar un vistazo, elige **Usar sin guardar**.

Prueba esta consulta en el editor SQL. Funciona en los tres motores sin crear ninguna tabla.

```sql
SELECT 42 AS ticket_id, 'closed' AS status, NULL AS assignee, '' AS note;
```

Fíjate en los dos últimos campos del inspector. Uno contiene el valor SQL `NULL` y el otro, una cadena vacía. En una tabla pueden parecer idénticos y, sin embargo, tu código puede tratarlos de formas muy distintas.

## ¿Qué incluye esta versión de prueba?

- **Explora y edita.** Examina columnas, claves e índices. Revisa los cambios en las tablas antes de guardarlos. En MySQL y SQLite, la edición de tablas está bloqueada al inicio y puedes activarla para la sesión actual. Los editores SQL de ambos motores siguen siendo de solo lectura.
- **Comprueba un cambio.** En PostgreSQL, fija un resultado como referencia, vuelve a ejecutar la consulta y compara los resultados. Guarda en Verify las comprobaciones que sueles repetir.
- **Comparte un pequeño ejemplo.** Con Shield eliges las columnas y las reglas de enmascaramiento. Revisa la muestra antes de compartirla. El enmascaramiento por sí solo no garantiza el anonimato.

## ¿Qué se queda en mi Mac?

Las consultas se envían al servidor que elijas o se ejecutan en tu archivo SQLite local. El servidor puede registrarlas. No necesitas una cuenta de ZackTable y la app no incluye servicios de analítica. No recibo tus consultas SQL ni tus resultados. Si envías una muestra a un asistente externo, su proveedor puede recibirla.

Los espacios de trabajo nuevos se guardan sin cifrar. Según tus ajustes, pueden incluir datos de conexión, borradores SQL, el historial y los valores anteriores de los campos que hayas editado. Revisa **Ajustes → General** antes de compartir un archivo. Desconéctate primero. En **Preparar desinstalación…** puedes revisar y eliminar los datos locales de la app. Las exportaciones, las copias de seguridad y las copias sincronizadas pueden seguir existiendo.

## Construyamos ZackTable juntos

Yo escribo el código en Swift. Tú sabes dónde hacen falta cinco clics y debería bastar con uno. 😉

- 💡 [Propón una idea](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) — «No paro de cambiar de pestaña solo para comprobar un valor».
- 🙋 [Haz una pregunta](https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a) — Cuéntame qué motor de base de datos usas y en qué paso te has atascado.
- 🐛 [Informa de un error](https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md) — Un ejemplo pequeño que pueda ejecutar me ayuda más que una página de registros.
- 🛠️ [Muestra lo que has creado](https://github.com/ZackTableApp/ZackTable/discussions/categories/show-and-tell) — Comparte una consulta ingeniosa para verificar datos con un ejemplo inventado.

Escribe en el idioma que prefieras. El código fuente de la app es privado. Aquí puedes dar forma a ZackTable sin escribir ni una sola línea de Swift.

> 🎁 **Si acepto tu propuesta, podrás usar ZackTable gratis de por vida**, con las mismas actualizaciones que quienes compren la app.

<details>
<summary><strong>Cómo funciona el programa de ideas</strong></summary>

1. Cuéntame qué intentaste hacer y en qué paso perdiste tiempo. Si ya hay un hilo sobre el tema, añade allí tu ejemplo.
2. Si acepto tu propuesta, te responderé en el hilo. Cuando publique el cambio, indicaré el número de compilación y explicaré cómo probarlo.
3. Antes del lanzamiento en el Mac App Store te confirmaré cómo recibirás la app. Si Apple permite usar códigos promocionales para este programa, te enviaré el tuyo en privado. [Canjéalo](https://support.apple.com/es-es/guide/app-store/fir075860b0c/mac) antes de que caduque. No hace falta comprar nada, puntuar la app ni escribir una reseña.

</details>

**Cualquiera puede leer lo que publiques aquí.** Usa ejemplos ficticios y revisa las capturas de pantalla antes de compartirlas. No publiques contraseñas, cadenas de conexión, datos de clientes, archivos del espacio de trabajo ni informes de seguridad.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡⚡</strong></p>
