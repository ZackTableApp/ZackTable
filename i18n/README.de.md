<p align="center">
  <img src="../Images/Icon.png" width="104" height="104" alt="ZackTable">
</p>
<h1 align="center">ZackTable</h1>
<p align="center">
  <strong>AI writes the code. You verify the data.</strong><br>
  Ein nativer Datenbank-Client für den Mac, wenn du mit KI programmierst.
</p>
<p align="center">
  <a href="../README.md">English</a> ·
  <strong>Deutsch</strong> ·
  <a href="README.zh-CN.md">简体中文</a> ·
  <a href="README.fr.md">Français</a> ·
  <a href="README.es.md">Español</a>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/releases/download/v2026.12.27-13/ZackTable-2026.12.27-13-arm64-preview.dmg"><strong>⬇ Testversion für Mac laden (.dmg)</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/releases/tag/v2026.12.27-13">Versionshinweise und SHA-256</a><br>
  <strong>2026.12.27 · Build 13</strong> · Apple Silicon · ab macOS 14<br>
  <em>Diese Testversion hat eine Ad-hoc-Signatur und ist nicht von Apple notarisiert. macOS kann den ersten Start blockieren.</em>
</p>
<p align="center">
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas"><strong>Idee teilen</strong></a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/discussions/categories/q-a">Frage stellen</a> ·
  <a href="https://github.com/ZackTableApp/ZackTable/issues/new?template=bug_report.md">Fehler melden</a>
</p>

Auf Deutsch heißt *zack!* *【tsak】* so viel wie „und schon ist’s erledigt!“

Dein KI-Assistent sagt, das Ticket sei geschlossen. Stimmt das? Drück **⌘P**, tipp ein paar Buchstaben ein und *zack!* Schon ist die Tabelle da. Schau dir den Status an. Sind auch beide Notizen noch da?

**ZackTable** ist eine schlanke Mac-App für Datenbanken, gebaut mit SwiftUI und AppKit. Klick auf **Neue Verbindung** und wähle ein Symbol. Mit **PostgreSQL** kannst du Daten abfragen und Änderungen prüfen. Mit **MySQL** liest du Daten vom Server, mit **SQLite** aus einer lokalen Datei. Beide sind schreibgeschützt. Du kannst auch `pg` eingeben und die Eingabetaste drücken. Die App gibt es auf Deutsch, Englisch, vereinfachtem Chinesisch und Spanisch.

- ⌨️ **Hieß die Spalte `created_at` oder `created_on`?** Beim Tippen schlägt dir der SQL-Editor Tabellen und Spalten aus deiner Datenbank vor. Öffne einen zweiten Tab, um die Ergebnisse zu vergleichen. Deine erste Abfrage bleibt dabei erhalten.
- 🔒 **Erst prüfen, dann verbinden.** Ein Klick auf das Symbol öffnet das Formular oder die Dateiauswahl. Erst mit **Verbinden** startet die Serververbindung. Du brauchst kein ZackTable-Konto. Die App sammelt keine Nutzungsstatistiken.
- ✏️ **Eine Zeile in PostgreSQL ändern.** Wähle eine Tabelle mit Primärschlüssel. Klick doppelt auf eine bearbeitbare Zelle. Mit **⌘S** kannst du Änderungen prüfen und bestätigen. Entfernte Datenbanken sind anfangs gesperrt.
- 🧹 **Dein Mac, deine Regeln.** Wählst du **Ohne Speichern**, bleibt der Verlauf neuer Abfragen nur im Arbeitsspeicher. Du kannst auch einen Ordner für deinen Arbeitsbereich wählen. Unter **Einstellungen → Deinstallation vorbereiten…** kannst du vor der Deinstallation deine Arbeitsbereiche und Einstellungen prüfen und gezielt entfernen.

![ZackTable in geteilter Ansicht: links eine Abfrage über zwei Tabellen mit Ergebnissen, rechts die Tabelle orders, alles mit Beispieldaten](../Images/Preview.png)

<p align="center"><strong>Fast. Native. Beautiful. Private. Simple.</strong></p>

## Warum ich ZackTable entwickelt habe

Ich wollte wissen, wohin meine Abfragen gehen und was eine Datenbank-App auf meinem Mac hinterlässt. Mit ZackTable kannst du beides selbst prüfen.

**Wohin gehen meine Abfragen?** Abfragen für PostgreSQL und MySQL gehen an den Server, den du auswählst. Er kann sie protokollieren. SQLite läuft auf deinem Mac. ZackTable sendet mir weder Abfragen noch Ergebnisse.

**Was bleibt auf meinem Mac?** MySQL und SQLite speichern keine Sitzung. Ein gespeicherter PostgreSQL-Arbeitsbereich kann Verbindungsdaten, den aktivierten SQL-Verlauf und ein Änderungsprotokoll mit alten und neuen Werten im Klartext enthalten. Das Passwortfeld und die Ergebnistabellen bleiben außen vor. Prüfe vor dem Teilen die lokalen Daten in den Einstellungen. Backups und synchronisierte Kopien können erhalten bleiben.

**Probier es aus.** Führe `SELECT 6 * 7` in einer Testdatenbank aus. Du siehst `42`. Wenn du den Verlauf in einem gespeicherten PostgreSQL-Arbeitsbereich aktivierst, findest du dort die Abfrage. CSV- und JSON-Exporte aus MySQL und SQLite enthalten die Originalwerte.

## Lass uns ZackTable gemeinsam entwickeln

💡 **Für deinen ersten Beitrag reicht ein Satz.**

Ich bin Entwickler und lebe in Deutschland. Mein KI-Assistent kann Swift. Aber ein genervtes „Muss ich dafür wirklich fünfmal klicken?“ ist ihm noch nie rausgerutscht. Dir bestimmt schon. 😉

An Open Source gefällt mir, dass alle die Werkzeuge mitgestalten können, die sie selbst nutzen. Der Quellcode von ZackTable ist privat, die Diskussion steht allen offen.

> „Kann ich in einer Bestellung auf `customer_id` klicken und direkt zum Kunden springen?“

[Teile deine Idee](https://github.com/ZackTableApp/ZackTable/discussions/categories/ideas) in der Sprache, die dir am liebsten ist. Du brauchst weder Code noch einen Pull Request.

> 🎁 **Wenn ich deine Idee übernehme, kannst du ZackTable lebenslang kostenlos nutzen.** Du bekommst dieselben Updates wie zahlende Nutzer.

Falls Apple für dieses Programm Promo-Codes erlaubt, schicke ich dir deinen Code privat, sobald ZackTable im Mac App Store erscheint. Wie du die App bekommst, gebe ich vor dem Start bekannt.

<details>
<summary><strong>Von deiner Idee zur kostenlosen Vollversion</strong></summary>

1. **Erzähl mir, was dich aufgehalten hat.** Was wolltest du tun? Wie sollte es deiner Meinung nach funktionieren? Falls es schon eine Diskussion dazu gibt, ergänze dort dein Beispiel.
2. **Verfolge deine Idee.** Wenn ich sie übernehme, antworte ich in der Diskussion und erkläre, was ich ändern will. Sobald die Änderung verfügbar ist, schreibe ich dort, ab welcher Version du sie ausprobieren kannst und wie das geht.
3. **Hol dir die Vollversion.** Falls du einen Code erhältst, [löse ihn im Mac App Store ein](https://support.apple.com/de-de/guide/app-store/fir075860b0c/mac), bevor er abläuft. Du musst nichts kaufen und keine Bewertung oder Rezension abgeben.

</details>

**Teile keine privaten Daten in öffentlichen Beiträgen.** Nutze erfundene Beispiele und prüfe deine Screenshots vor dem Hochladen. Lass Passwörter, Verbindungszeichenfolgen, Kundendaten und Dateien aus deinem Arbeitsbereich weg.

<p align="center"><strong>Code fast. Check faster. Zack! ⚡</strong></p>
