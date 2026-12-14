# Jahrmarkt

Würfel vergessen? Zufallsgeneratoren aller Art im Rummel-Look: Würfel,
Münzwurf, Zufallszahl, Glücksrad, Pantomime-Begriffe und Klassiker wie
Schere-Stein-Papier. Als einzelnes HTML-Dokument, ohne Server, ohne Tracking,
ohne externe Abhängigkeiten.

**Live:** https://btm404.github.io/Jahrmarkt/

---

## Was die Anwendung kann

| Bereich | Funktion |
|---------|----------|
| **Würfel** | 1 bis 5 Würfel, Arten W4, W6, W8, W10, W12, W20 und W30, Summe mit Rechenweg; einzelne Würfel lassen sich für den nächsten Wurf halten |
| **Zahl** | Zufallszahl von–bis (±999.999.999), bis zu 100 Zahlen ohne Wiederholung, auf Wunsch sortiert |
| **Münze** | Münzwurf Kopf oder Zahl mit eigener Münze im römischen Stil und Wendeanimation |
| **Begriffe** | 300 Begriffe zum Vorspielen (leicht und schwer), ohne Wiederholung bis zum Neumischen; verdeckt ziehen, Sanduhr 30/60/90 s |
| **Glücksrad** | Eigene Liste (2–100 Einträge) als Los, Glücksrad (bis 24 Felder) oder Einteilung in 2 bis 8 Teams; Gezogenes auf Wunsch entfernen |
| **Klassiker** | Schere-Stein-Papier gegen die Rechenmaschine mit Spielstand, Ja/Nein, „Wer fängt an?“ (2–20 Personen oder Namen aus der Liste), Streichholz ziehen |
| **Darstellung** | Tag im Rummel-Look, Nacht in Schwarz mit Neonfarben; folgt der Geräteeinstellung, im Zahnrad umschaltbar |

---

## Bedienung

Oben einen Bereich wählen, Einstellungen setzen und den großen Knopf drücken.
Ergebnisse werden für Screenreader angesagt; alles ist per Tastatur bedienbar.
Je Bereich zeigt „Verlauf“ die letzten zehn Ergebnisse, solange die Seite offen
ist. „Zurücksetzen“ stellt alles auf den Anfang.

„Teilen“ erzeugt einen Link mit den Einstellungen und der eigenen Liste (bis
2.000 Zeichen) – nie mit Ergebnissen. Die Angaben stehen hinter „#“; dieser
Teil wird nicht an einen Server übertragen.

Alles läuft ausschließlich im Browser; es wird nichts gespeichert und nichts
übertragen.

---

## Annahmen & Grenzen

- Zufall ausschließlich aus dem Zufallsgenerator des Browsers
  (`crypto.getRandomValues`) mit Verwerfungsverfahren: Werte, die einen Rest
  ungleich verteilen würden, werden verworfen – jedes Ergebnis ist exakt gleich
  wahrscheinlich.
- Mischen nach Fisher–Yates; Ziehen ohne Wiederholung ohne Rückgriff auf
  bereits gezogene Werte.
- Beim Glücksrad steht das Ergebnis vor dem Drehen fest; die Animation läuft
  genau zu diesem Feld.
- Geprüft mit Chi-Quadrat-Tests über je mindestens 1 Mio. Ziehungen; absichtlich
  verzerrte Generatoren fallen dabei durch.
- Zum Spielen gedacht – nicht für Verlosungen mit rechtlicher Bedeutung.
- Bewusst ohne Töne, Schütteln, Bestenliste oder Online-Funktion.

---

## Technik

- Eine einzige HTML-Datei, reines HTML/CSS/JavaScript, keine Frameworks.
- Grafiken (Würfel, Münze, Glücksrad, Hände, Streichhölzer) als eigenes
  Inline-SVG; vollständig offline lauffähig.
- Keine Cookies, keine Speicherung auf dem Gerät, kein Tracking.
- Strenge Content Security Policy: Die Seite darf nichts von außen nachladen.
- Hell- und Dunkelmodus (folgt der Geräteeinstellung, im Zahnrad umschaltbar).
- Bei „reduzierte Bewegung“ erscheinen Ergebnisse ohne Animation.
- Web-App-Manifest für „Zum Home-Bildschirm“.
- `index.html` ist minifiziert.

---

## Schriften

- Holtwood One SC – © 2011 The Holtwood Project Authors, SIL Open Font License 1.1.
- Bungee – © 2023 The Bungee Project Authors, SIL Open Font License 1.1.
- Silkscreen – © 2001 The Silkscreen Project Authors, SIL Open Font License 1.1.
- Shrikhand – © 2015 Jonny Pinhorn, SIL Open Font License 1.1.
- Cinzel – © 2020 The Cinzel Project Authors, SIL Open Font License 1.1
  (nur als Buchstabenumrisse in der Münze).

Siehe [OFL.txt](OFL.txt).

---

© 2026 tangomike. Alle Rechte vorbehalten. Siehe [LICENSE](LICENSE).
[Übersicht & Datenschutz](https://btm404.github.io/)
