# SmartSlots

**Termine effizient organisieren:** SmartSlots sammelt die Antworten einer Terminumfrage und verteilt die Gespräche. Die Antworten kommen entweder aus einer eigenen Umfrage (Link an die Eltern, mit Konto) oder aus einer CSV- oder Excel-Datei (z. B. aus Nuudel, Rallly, Doodle, Framadate, Microsoft Forms oder Google Forms, auch ohne Konto).

- alle Familien bekommen einen Termin, wenn das irgendwie geht
- an möglichst wenigen Tagen und ohne Leerzeiten
- wer keinen Termin bekommen kann, steht mit Grund in einer Liste
- Familien lassen sich zu einem gemeinsamen Termin zusammenfassen
- anspruchsvolle Gespräche folgen nach Möglichkeit nicht direkt aufeinander
- Fachpersonen (z. B. SHP, Logopädie, DaZ) lassen sich einzelnen Gesprächen zuteilen: Diese Gespräche liegen dann nur dort, wo Familie, Lehrperson und Fachperson können, und für die Fachperson möglichst an einem Tag und direkt nacheinander
- sind alle eingeteilt, gibt es für jede Familie eine fertige Nachricht mit Datum, Zeit und Ort (per Sie oder Du), zum Herunterladen oder Kopieren
- die Verteilung gibt es als Liste oder als Wochenansicht (Tage nebeneinander, Viertelstunden untereinander) und als Kalenderdatei (.ics) für Outlook, Google oder Apple Kalender
- die Termine einer eigenen Umfrage lassen sich als Liste erfassen (mit Pfeilen im 5-Minuten-Takt, Termin dazwischen einfügen, Tag duplizieren) oder in einer Wochenansicht mit der Maus aufziehen
- in einer eigenen Umfrage lässt sich festlegen, wie viele Termine mindestens passen müssen, bevor die Eltern ihre Antwort senden können

Bei einer eigenen Umfrage erscheint jede neue Antwort automatisch, und die Verteilung passt sich an. Fachpersonen füllen dieselbe Umfrage aus; danach wählt man ihre Antwort aus und teilt sie den Gesprächen zu. Die Eltern geben unter «Angaben Erziehungsberechtigte» ihren eigenen Vor- und Nachnamen an.

**Wochenplan (Stundenplan):** Für wiederkehrende Lektionen, z. B. Logopädie oder andere Förderlektionen. Die Planende legt Wochentage und Lektionen fest und sperrt, was ihr nicht passt. Die Lehrpersonen geben über den Link an, welche Lektionen passen (passt / wenn's sein muss / passt nicht) und wie viele ihre Klasse braucht. SmartSlots erstellt daraus den Plan; Lektionen verschiedener Klassen lassen sich per Drag & Drop zusammenlegen.

**Terminfindung (Doodle-Prinzip):** Ein gemeinsames Datum finden, z. B. für eine Sitzung oder einen Elternabend. Mögliche Termine vorschlagen, den Link an alle schicken; die Auswertung zeigt für jeden Termin, wer kann (Ja / wenn nötig / nein), und markiert den besten. Mit «Festlegen» wird der Termin bestimmt: Wer den Link öffnet, sieht ihn, und es gibt ihn als Kalenderdatei (.ics).

**Startseite:** Nach dem Anmelden wählt man das Werkzeug: Terminfindung, Terminverteilung oder Therapie-Stundenplan (Wochenplan). Fachlehrpersonen-Stundenpläne (z. B. TTG) und Raum- und Hallenpläne sind in Vorbereitung. Unter «Meine SmartSlots» stehen alle SmartSlots mit ihrem Werkzeug, auf Wunsch gefiltert.

Mit Konto (Supabase) werden die SmartSlots gespeichert, sodass man jederzeit weiterarbeiten kann. Ohne Konto wird nichts gespeichert.

**Online:** https://www.smartslots.ch

## Aufbau

| Datei | Inhalt |
| --- | --- |
| `index.html` | die ganze Anwendung (läuft im Browser, ohne eigenen Server) |
| `umfrage.html` | die Seite, auf der die Eltern antworten (über den Link aus einer eigenen Umfrage) |
| `smartslot-config.js` | Adresse und öffentlicher Schlüssel des Supabase-Projekts |
| `supabase/smartslot.sql` | Tabelle und Zugriffsregeln für Supabase |
| `supabase/ANLEITUNG.md` | Einrichtung Schritt für Schritt |
| `supabase/emails/` | E-Mail-Vorlagen auf Deutsch mit Logo (Konto bestätigen, Passwort vergessen) |
| `bilder/` | Logo und Symbole |
