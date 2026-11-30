# Changelog

## 0.4.1

- „Woche planen“ zeigt jetzt den Fortschritt („Plane Woche …“ mit Balken); die Seite bleibt
  währenddessen bedienbar.
- Planung deutlich schneller: Zutaten und Vorlieben werden einmal pro Planung vorbereitet
  (500 Rezepte: ca. 0,4 s statt über 20 s), Rechenzeit ist begrenzt.

## 0.4.0

- Bessere Duplikat-Erkennung: gleiche Titel unabhängig von Bindestrichen, Leerzeichen und
  „Soße/Sauce“, sehr ähnliche Titel sowie ähnliche Titel mit weitgehend gleichen Zutaten.
  Der Planer behandelt solche Rezepte als ein Gericht.
- Neue Ansicht „Mögliche Duplikate prüfen“ im Katalog: Versionen nebeneinander mit Foto, Werten und
  abweichenden Zutaten, Empfehlung der vollständigsten Version, „Nur diesen behalten“, „Löschen“ und
  „Das sind verschiedene Gerichte“ (wird gemerkt).
- Filter „Gleicher Titel“ heißt jetzt „Mögliche Duplikate“.

## 0.3.0

- Suche oben in jeder Ansicht und im Katalog: mehrere Wörter (alle müssen passen), durchsucht Titel,
  Zutaten, Kategorien, Küche und Zubereitung; mit „-“ ausschließen (z. B. `hähnchen -pilze`).
  Treffer zeigen, welche Zutaten passen.
- Katalog-Filter nach Gruppen: Anbieter, Hauptzutat, Kategorie, Küche, Sonstiges (u. a. „Zu prüfen“,
  „Gleicher Titel“, „Ohne Foto“) mit Anzahl; innerhalb einer Gruppe „oder“, zwischen Gruppen „und“.
- Wochenplan: Hauptzutat schnell auf „alle“ oder „keine“ setzen, mit Anzahl passender Rezepte.
- Fehler behoben: Nach einem Fensterwechsel wurden Änderungen an den Vorlieben teils nicht übernommen
  (z. B. Wochenplan „nur Geflügel“ enthielt andere Gerichte).

## 0.2.2

- Wochenplan: Rezepte mit gleichem Titel gelten als dasselbe Gericht und kommen nicht mehr zweimal
  in eine Woche (auch nicht beim Tauschen).
- Rezepte: neuer Filter „Gleicher Titel“ zum Finden doppelt benannter Rezepte; der Filter
  „Zu prüfen“ wird jetzt angezeigt.

## 0.2.1

- Große Sicherungen (ZIP mit Fotos) werden in Teilen zu 4 MB hochgeladen. Damit klappt das Einlesen
  auch über Home Assistant und Tunnel wie Cloudflare, die die Größe einzelner Uploads begrenzen.

## 0.2.0

- Fotos der fertigen Gerichte: werden beim Einlesen automatisch aus der Karte übernommen
  (eingebettetes Foto bei PDFs mit Text, ausgeschnitten bei Scans und Fotos, mit Claude über die
  von Claude erkannte Lage) und im Katalog, in der Detailansicht und im Wochenplan angezeigt.
- Foto pro Rezept ersetzen oder entfernen.
- Sicherung als ZIP mit Fotos; Einlesen von ZIP- und JSON-Sicherungen; Foto-Ordner nachladen.
- Datei-Verweise (Originalkarte, Foto) setzt nur noch der Server.

## 0.1.0

- Erste Version: Rezeptkarten einlesen (kostenlos per Texterkennung oder mit Claude), Katalog mit
  Prüfansicht, Wochenplan mit Resteverwertung, Einkaufszettel mit Übergabe an Home-Assistant-Listen.
