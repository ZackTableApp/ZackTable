<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  PostgreSQL · MySQL · SQLite<br>Mit SwiftUI und AppKit von Hand für den Mac gebaut.
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2027.01.02-16/ZackTable-2027.01.02-16-arm64-preview.dmg"><strong>⬇ Testversion für Mac laden (.dmg)</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2027.01.02-16">Versionshinweise und SHA-256</a><br>
  <strong>2027.01.02 · Build 16</strong> · Apple Silicon · ab macOS 14<br>
  <em>Diese Testversion hat eine Ad-hoc-Signatur und ist nicht von Apple notarisiert. macOS kann den ersten Start blockieren.</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Idee teilen</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Frage stellen</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Fehler melden</a>
</p>

Auf Deutsch heißt *zack!* *【tsak】* so viel wie „und schon ist’s erledigt!“

Ich bin unabhängiger Entwickler und lebe in Deutschland. Ich habe ZackTable für den Moment gebaut, in dem alle Tests grün sind und ich trotzdem noch mal kurz in der Datenbank nachsehen will.

> „Ticket #42 ist geschlossen.“ Prima. Sind beide Notizen noch da?

So macht mir Debuggen Spaß. Eine kleine Frage, ein Tastenkürzel, zwei Zeilen zum Prüfen. Spring mit **⌘P** zur Tabelle, wähle eine Zeile aus und öffne den Inspektor. Über einen Fremdschlüssel kommst du direkt zum verknüpften Datensatz.

![ZackTable in geteilter Ansicht mit einer Abfrage und einer Tabelle mit fiktiven Bestellungen](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Probier’s auf deinem Mac aus

Klick auf **Neue Verbindung** und wähle PostgreSQL, MySQL oder eine lokale SQLite-Datei. Fang mit einer Testdatenbank an. Wenn du dich nur umschauen möchtest, wähle **Ohne Speichern**.

Mit dieser kleinen Abfrage kannst du den SQL-Editor testen. Sie läuft auf allen drei Datenbanken, ohne eine Tabelle anzulegen.

```sql
SELECT 42 AS ticket_id, 'closed' AS status, NULL AS assignee, '' AS note;
```

Schau dir im Inspektor die letzten beiden Felder an. Im einen steht SQL `NULL`, im anderen eine leere Zeichenfolge. Im Tabellengitter sehen die beiden manchmal gleich aus. Für deinen Code kann der Unterschied entscheidend sein.

## Was steckt in dieser Testversion?

- **Daten ansehen und bearbeiten.** Schau dir Spalten, Schlüssel und Indizes an. Prüfe deine Änderungen vor dem Speichern. Bei MySQL und SQLite ist die Tabellenbearbeitung zunächst gesperrt. Du kannst sie für die aktuelle Sitzung freigeben. Die SQL-Editoren beider Datenbanken bleiben schreibgeschützt.
- **Änderungen prüfen.** Lege in PostgreSQL ein Abfrageergebnis als Vergleichsbasis fest, führe die Abfrage erneut aus und vergleiche die Ergebnisse. Mit Verify speicherst du Prüfungen, die du öfter brauchst.
- **Ein kleines Beispiel teilen.** Mit Shield bestimmst du selbst, welche Spalten du wie maskierst. Prüfe das Beispiel vor dem Teilen. Maskierung allein garantiert keine Anonymität.

## Was bleibt auf meinem Mac?

Deine Abfragen gehen an den Server deiner Wahl oder laufen lokal mit deiner SQLite-Datei. Der Server kann Abfragen protokollieren. Du brauchst kein ZackTable-Konto. Die App sammelt keine Nutzungsstatistiken. Ich erhalte weder deine SQL-Abfragen noch die Ergebnisse. Wenn du ein Beispiel an einen externen Assistenten schickst, kann dessen Anbieter es erhalten.

Neue Arbeitsbereiche werden unverschlüsselt gespeichert. Je nach Einstellung können sie Verbindungsdaten, SQL-Entwürfe, den Verlauf und ursprüngliche Werte bearbeiteter Felder enthalten. Schau vor dem Teilen einer Datei unter **Einstellungen → Allgemein** nach. Trenne zuerst die Verbindung. Mit **Deinstallation vorbereiten…** kannst du dann lokale App-Daten prüfen und löschen. Exporte, Backups und synchronisierte Kopien können danach noch vorhanden sein.

## Lass uns ZackTable gemeinsam entwickeln

Ich schreibe den Swift-Code. Du weißt, wo du fünfmal klickst, obwohl einmal reichen sollte. 😉

- 💡 [Schlag eine Idee vor](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) — „Ich wechsle ständig zwischen diesen beiden Tabs, nur um einen Wert zu prüfen.“
- 🙋 [Stell eine Frage](https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a) — Welche Datenbank nutzt du und wo hakt’s?
- 🐛 [Melde einen Fehler](https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md) — Ein kleines Beispiel, das ich selbst ausführen kann, hilft mir mehr als eine ganze Seite Logs.
- 🛠️ [Zeig, was du gebaut hast](https://github.com/ZackTableApp/ZackTable/discussions/categories/show-and-tell) — Teile eine clevere SQL-Abfrage zum Prüfen von Daten. Denk dir dafür ein paar Beispieldaten aus.

Schreib in deiner Sprache. Der Quellcode der App ist privat. Hier kannst du ZackTable mitgestalten, ohne eine Zeile Swift zu schreiben.

> 🎁 **Wenn ich deine Idee übernehme, kannst du ZackTable lebenslang kostenlos nutzen.** Du bekommst dieselben Updates wie zahlende Nutzer.

<details>
<summary><strong>So funktioniert das Ideenprogramm</strong></summary>

1. Erzähl mir, was du versucht hast und wo du Zeit verloren hast. Falls es schon eine Diskussion dazu gibt, ergänze dort dein Beispiel.
2. Wenn ich die Idee übernehme, antworte ich dir in der Diskussion. Sobald die Änderung verfügbar ist, poste ich dort die Build-Nummer und erkläre, wie du sie ausprobierst.
3. Vor dem Start im Mac App Store gebe ich bekannt, wie du die App bekommst. Falls Apple für dieses Programm Promo-Codes erlaubt, schicke ich dir deinen Code privat. [Löse ihn ein](https://support.apple.com/de-de/guide/app-store/fir075860b0c/mac), bevor er abläuft. Du musst nichts kaufen und keine Bewertung oder Rezension abgeben.

</details>

**Alle Beiträge sind öffentlich.** Nutze erfundene Beispiele und prüfe deine Screenshots vor dem Hochladen. Poste keine Passwörter, Verbindungszeichenfolgen, Kundendaten, Arbeitsbereichsdateien oder Berichte über Sicherheitslücken.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡⚡</strong></p>
