Eine Übersicht aller Befehle ich weiß wir haben sie schon auf der website im code im start text und vlt. iwo im readme, aber vielleicht wärs gut einen Zentralen ort zu haben, von dem aus man sich die sachen rauskopieren kann oder befehle eintragen die noch nicht verfügbar sind:


## Befehle, die so an Botfather kopiert werden können
```
start - Wilkommensnachricht
info - Alle Befehle mit Erklärung
config - Einstellungsdialog
abo - Infofeed (Uhrzeit: /abo HHMM)
stopabo - Infofeed ausschalten
language - Sprache ändern (/language en)
heute - Zeigt das Essen von Heute
morgen - Zeigt das Essen von Morgen
übermorgen - Zeigt das Essen von Übermorgen
essen - Zeigt das Essen in X Tagen (/essen X)
```

## Alle Befehle mit Alias

* `/start` Wilkommensnachricht und der User wird in die Datenbank eingetragen.
* `/info`, `/list`, `/help` Listet alle Befehle mit Erklärung auf.
* `/config`, `/prefs`, `/settings`, `/einstellungen` Zeigt einen interaktiven Einstellungsdialog
* `/abo` Aktiviert den täglichen Infofeed, kann um eine Uhrzeit im HHMM Format ergänzt werden. Beispiel: `/abo 1752`
* `/stopabo` Kündigt den täglichen Infofeed.
* `/lan`, `/language`, `/sprache` Gefolgt vom Ländercode, lässt den User die Sprache wechseln. Beispiel: `/lan de` * (in Arbeit)
* `/heute`, `/essen`, `/essen 0`, `/today` Zeigt das Essen von Heute
* `/morgen`, `/essen 1`, `/tomorrow` Zeigt das Essen von Morgen
* `/übermorgen`, `/essen 2`, `/dayaftertomorrow`, `/thedayaftertomorrow` Zeigt das Essen von Übermorgen
* `/überübermorgen`, `/essen 3`, /thedayafterthedayaft... ok lassen wir das
`/essen 8`, `/essen 99` Orakel text