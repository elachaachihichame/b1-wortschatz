# Goethe B1 Wortschatz – App

2880 Wörter der Goethe/ÖSD-B1-Wortliste mit arabischer Bedeutung, 80 pro Tag (36 Tage).
Lernkarten, Quiz in beide Richtungen, Schreiben, Suche, deutsche Aussprache und YouGlish-Videos direkt in der App.

App: https://goethe-b1-wortschatz.vercel.app/

## Aufbau
- **Vercel** liefert die App aus (statische Dateien, kein Build).
- **Supabase** (Projekt `b1-wortschatz`): Anmeldung mit E-Mail und Passwort, Fortschritt in der Tabelle `public.progress` (eine Zeile pro Person, Row Level Security: jede Person sieht nur ihre eigene Zeile). Neue Anmeldungen sind abgeschaltet: Konten legt nur der Admin an.
- **GitHub Pages** liefert nur `yg.html` für YouGlish aus. Weil das eine andere Adresse ist als die App, kann das YouGlish-Skript die Anmeldung der App nicht lesen. Wer die App über github.io öffnet, wird zu Vercel weitergeleitet.

## Funktionen mit Supabase
- `progress`: Lernstand, Verlauf pro Tag (für „Fortschritt“) und falsch beantwortete Wörter.
- `duels`, `duel_answers`, Funktion `join_duel`: Online-Duell für zwei Personen (Beitritt per 5-stelligem Code).
- `caption_tr`: gemeinsamer Zwischenspeicher für die arabische Übersetzung der YouGlish-Untertitel. Übersetzt wird mit MyMemory (kostenlos, Tageslimit pro Gerät), jeder Satz nur einmal.

## Wortdaten (`words.json`)
Jeder Eintrag: `[Wort, Formen, Arabisch, Hinweis, Region, [Synonym], Beispielsatz, Beispiel auf Arabisch, [[Verb + Präposition + Kasus, Arabisch]]]` (das letzte Feld nur bei Verben mit Präposition).
- Verben mit Präpositionen nach der PONS-Liste „Verben mit Präpositionen“: 111 Verbindungen (Präposition und Kasus) mit arabischer Bedeutung. Die drei Verben, die in der B1-Liste fehlten (sich beziehen, hindern, zusehen), stehen am Ende, damit der gespeicherte Lernstand gleich bleibt.
- Synonyme aus OpenThesaurus (LGPL), von Hand geprüft; 2144 Wörter haben eines.
- Beispielsätze aus Tatoeba (CC BY 2.0 FR); fehlt die arabische Übersetzung, übersetzt die App sie beim ersten Anzeigen und speichert sie in `caption_tr`.
- Ein Wort gilt als „gelernt“ nach drei richtigen Antworten; hat es ein Synonym, muss die dritte im Synonym-Quiz sein.

## Neue Person hinzufügen
Supabase → Authentication → Users → „Add user“ → „Create new user“ → E-Mail und ein Start-Passwort eingeben, „Auto Confirm User“ anhaken. Die Person kann das Passwort danach in der App unter „Konto“ ändern.

## Installieren
- Windows: Adresse in Edge oder Chrome öffnen → Symbol „App installieren“ in der Adressleiste.
- Android: Adresse in Chrome öffnen → Menü ⋮ → „App installieren“.

## Aktualisieren
Geänderte Dateien hier auf GitHub hochladen (für `yg.html` und die Weiterleitung) und in Vercel neu bereitstellen („Deploy to an existing project“ mit allen Dateien).

YouGlish: Powered by YouGlish.com. Nur für den privaten, nicht kommerziellen Gebrauch.
