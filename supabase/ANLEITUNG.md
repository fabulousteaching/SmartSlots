# SmartSlots mit Anmeldung einrichten

SmartSlots speichert deine Umfragen und Verteilungen bei [Supabase](https://supabase.com) (Datenbank und Anmeldung, gratis für kleine Projekte).
Solange in `smartslot-config.js` nichts eingetragen ist, läuft SmartSlots ohne Anmeldung.

Die Menünamen in Supabase ändern sich ab und zu leicht. Die Wege unten stimmen sinngemäss.

## 1. Projekt erstellen

1. Auf supabase.com ein Konto erstellen und **New project** wählen.
2. Name z. B. `smartslot`. **Region in Europa** wählen (z. B. Frankfurt).
3. Das Datenbank-Passwort gut aufbewahren (SmartSlots braucht es nicht, aber Supabase fragt manchmal danach).

## 2. Tabelle anlegen

1. Links **SQL Editor** öffnen, **New query**.
2. Den ganzen Inhalt von `supabase/smartslot.sql` einfügen und **Run** klicken.
3. Es erscheint «Success. No rows returned». Mehrmals ausführen schadet nicht.

Das SQL legt die Tabellen an (`smartslots` sowie `polls` und `poll_responses` für eigene Umfragen) und sorgt dafür, dass jede Person nur ihre eigenen SmartSlots sieht. Eltern können über den Link antworten, sehen aber nur die Umfrage und ihre eigene Antwort.

**Nach einem Update von SmartSlots:** Das SQL einfach nochmals ganz ausführen. Bestehende SmartSlots, Umfragen und verschickte Links bleiben dabei erhalten.
**Für die Fachlehrpersonen- und Raumpläne (Dezember 2026) ist das nötig:** Ihr Link speichert Zusatzangaben (Klasse, Wünsche, Pensum) in einer neuen Spalte. Bis das SQL nachgeführt ist, lässt sich dort kein Link erstellen (SmartSlots zeigt einen Hinweis); planen geht trotzdem.
Wer das SQL mit den eigenen Links für Fachpersonen (kurz im Dezember 2026) schon ausgeführt hat, kann es nochmals ausführen: Es räumt diese Ergänzung wieder weg. Nötig ist das nicht.

## 3. Adresse der Seite eintragen

**Authentication → URL Configuration**

- **Site URL:** `https://www.smartslots.ch/`
- **Redirect URLs:** `https://www.smartslots.ch/**` hinzufügen. Die alte Adresse `https://fabulousteaching.github.io/SmartSlots/**` darf in der Liste bleiben.

Dorthin führen die Links in den E-Mails (Konto bestätigen, Passwort vergessen).

## 4. E-Mails

Der eingebaute E-Mail-Versand von Supabase ist nur zum Testen da: Er schickt nur an Mitglieder des eigenen Supabase-Teams und nur etwa 2 E-Mails pro Stunde. Damit sich andere Personen selbst ein Konto erstellen können, gibt es zwei Wege:

**Schnell:** Unter **Authentication → Sign In / Providers → Email** die Option **Confirm email** ausschalten.
Neue Konten sind dann sofort aktiv, ohne Bestätigungs-E-Mail. Nachteil: «Passwort vergessen» funktioniert so nur für Mitglieder des Supabase-Teams.

**Richtig:** Einen eigenen E-Mail-Versand (SMTP) eintragen, in den E-Mail-Einstellungen unter **Authentication** (SMTP Settings).
Zum Beispiel mit Brevo (gratis bis 300 E-Mails pro Tag) oder mit dem Postausgang der Schule.
Danach unter **Authentication → Rate Limits** die Zahl der E-Mails pro Stunde nach Bedarf erhöhen.

Ebenfalls unter **Authentication → Sign In / Providers → Email** empfohlen:

- **Minimum password length:** 8 (SmartSlots verlangt das auch).

### Deutsche E-Mails mit Logo

Im Ordner `supabase/emails` liegen zwei fertige Vorlagen auf Deutsch, mit dem SmartSlots-Logo. Unter **Authentication → Emails** (Reiter **Templates**) eintragen:

| Vorlage in Supabase | Betreff | Inhalt (Message body) |
|---|---|---|
| **Confirm signup** | `SmartSlots: Bitte bestätige deine E-Mail-Adresse` | ganzer Inhalt von `konto-bestaetigen.html` |
| **Reset password** | `SmartSlots: Neues Passwort setzen` | ganzer Inhalt von `passwort-zuruecksetzen.html` |

Jeweils die Datei auf GitHub öffnen, oben rechts auf **Copy raw file** klicken, in Supabase den bisherigen Text im Feld **Message body** ganz ersetzen und **Save changes** drücken.

Die Links in diesen E-Mails führen direkt zu SmartSlots (`www.smartslots.ch/?token_hash=…`). Eingelöst wird ein Link erst, wenn man auf der Seite «Passwort speichern» bzw. «Konto bestätigen» drückt. So kann ihn kein Virenscanner im Postfach vorher verbrauchen, und nach «Passwort vergessen» ist man erst angemeldet, wenn das neue Passwort gespeichert ist.
Dafür muss die **Site URL** (Schritt 3) auf `https://www.smartslots.ch/` stehen.

Den Absender stellt man in den **SMTP Settings** ein: bei **Sender name** `SmartSlots` eintragen.

## 5. Schlüssel in SmartSlots eintragen

Beim Projekt auf **Connect** klicken (oder **Project Settings → API Keys**) und zwei Werte kopieren:

- die **Project URL** (`https://….supabase.co`)
- den **Publishable key** (`sb_publishable_…`) oder den älteren **anon public** Schlüssel

Beide in `smartslot-config.js` eintragen. Diese beiden Werte dürfen öffentlich sein.
Den **secret** bzw. **service_role** Schlüssel nie eintragen und nie weitergeben.

## 6. Online stellen

Auf GitHub beim Repository **Settings → Pages** öffnen, bei **Source** «Deploy from a branch» wählen, dann **main** und **/ (root)**, und speichern.
Nach ein bis zwei Minuten läuft SmartSlots unter `https://fabulousteaching.github.io/SmartSlots/`.

### Eigene Domain (www.smartslots.ch, bei Infomaniak)

Reihenfolge einhalten: zuerst DNS, dann GitHub.

1. **Infomaniak-Manager → Domain smartslots.ch → DNS-Zone.**
   Bestehende **A**- und **AAAA**-Einträge für `smartslots.ch` (Name leer bzw. `@`) und alle Einträge für `www` löschen.
   **MX**- und **TXT**-Einträge (E-Mail) nicht anfassen.
2. Neu eintragen:

   | Typ | Name | Ziel |
   | --- | --- | --- |
   | CNAME | `www` | `fabulousteaching.github.io` |
   | A | *(leer)* | `185.199.108.153` |
   | A | *(leer)* | `185.199.109.153` |
   | A | *(leer)* | `185.199.110.153` |
   | A | *(leer)* | `185.199.111.153` |
   | AAAA | *(leer)* | `2606:50c0:8000::153` |
   | AAAA | *(leer)* | `2606:50c0:8001::153` |
   | AAAA | *(leer)* | `2606:50c0:8002::153` |
   | AAAA | *(leer)* | `2606:50c0:8003::153` |

3. **GitHub → Repository SmartSlots → Settings → Pages → Custom domain:** `www.smartslots.ch` eintragen und **Save**. GitHub prüft die DNS-Einträge; das kann von ein paar Minuten bis einige Stunden dauern.
4. Sobald es geht, **Enforce HTTPS** anhaken.
5. In Supabase die Adresse unter **Authentication → URL Configuration** anpassen (siehe Schritt 3 oben).

Danach läuft SmartSlots unter `https://www.smartslots.ch`. `smartslots.ch` und die alte Adresse `fabulousteaching.github.io/SmartSlots/` leiten automatisch dorthin weiter, auch bereits verschickte Umfrage-Links.
Nach einer Änderung kann es ein paar Minuten dauern, bis GitHub Pages die neue Version zeigt.

Vorschau-Adressen wie raw.githack.com nur zum Ausprobieren verwenden: Dort teilen sich viele fremde Seiten dieselbe Adresse, und die Anmeldung wäre weniger geschützt.

## Gut zu wissen

- **Pause bei Gratis-Projekten:** Supabase pausiert Gratis-Projekte nach etwa 7 Tagen ohne Nutzung. Die Daten bleiben erhalten. Beim Projekt in Supabase **Restore** klicken, dann geht es nach ein paar Minuten weiter. Während der Pause meldet SmartSlots «Keine Verbindung zum Server». Am besten vor den Elterngesprächen kurz prüfen. Bezahlte Projekte werden nicht pausiert.
- **Datenschutz:** In den SmartSlots stehen Namen von Familien und ihre Antworten. Viele Schulen haben Regeln, wo solche Daten liegen dürfen. Im Zweifel bei der Schulleitung nachfragen.
- **Eigene Umfragen** gibt es nur mit Konto. Die Eltern brauchen kein Konto: Sie öffnen den Link (`umfrage.html?t=…`), tragen ihren Namen ein (Pflichtfeld) und haken die Termine an, die passen («Passt», falls erlaubt auch «Wenn nötig»). Termine ohne Haken gelten als «passt nicht»; mehr als die Mindestanzahl müssen sie nicht anwählen. Wer den Link hat, kann antworten. Darum den Link nur den Eltern schicken und die Umfrage schliessen, wenn alle geantwortet haben.
- **Fachpersonen am Gespräch:** Die SHP, Logopädin usw. füllt dieselbe Umfrage aus wie die Eltern. Danach unter «Fachpersonen am Gespräch» ihre Antwort auswählen, die Funktion eintragen und bei «Dabei bei» die Gespräche antippen. Wer nicht bei der Umfrage mitmacht, lässt sich auch von Hand erfassen; die Zeiten trägt man dann in der Tabelle ein.
- **Namen:** Unter «Angaben Erziehungsberechtigte» geben die Eltern ihren eigenen Vor- und Nachnamen an (nicht den des Kindes), so lassen sich zwei Antworten von beiden Elternteilen unterscheiden; in SmartSlots steht dann «Meier, Anna». In den Nachrichten gibt es dafür {Vorname} und {Nachname} (z. B. «Liebe Familie {Nachname}»).
- **Mindestens passende Termine:** Im Umfrage-Formular (beim Erstellen und beim Bearbeiten) wählen, wie viele Termine die Eltern mindestens mit Ja oder Wenn nötig beantworten müssen. Erst dann lässt sich die Antwort senden; ein Zähler zeigt, wie viele schon passen. Beim Wochenplan gilt die Zahl für jeden Stundenplan. Bisherige Antworten bleiben gültig, die Regel gilt für neue und geänderte Antworten. Eine Ergänzung in Supabase braucht es dafür nicht.
- **Name und Titel:** Der Name des SmartSlots ist auch der Titel der Umfrage. Umbenennen ändert beides, auch auf der Seite der Teilnehmenden.
- **Termine erfassen:** Bei «Termine» oben zwischen **Liste** und **Woche** wählen. In der Woche mit der Maus über die Viertelstunden ziehen, z. B. von 16:00 bis 16:30, das gibt einen Termin. In der Liste verschieben die Pfeile neben der Zeit einen Termin um 5 Minuten (die späteren rücken mit), und zwischen zwei Terminen erscheint beim Darüberfahren «+ Termin einfügen».
- **Antworten aktualisieren:** Neue Antworten erscheinen alle 20 Sekunden von selbst. Der Knopf «Antworten aktualisieren» oben in der Umfrage holt sie sofort und meldet z. B. «✓ 1 neue Antwort (Keller, Ben)» oder «✓ Keine neuen Antworten».
- **Aufbau der Verteilung:** Oben steht, wie gut es aufgeht (z. B. «✓ 6 von 6 Familien an 2 Tagen, ohne Lücken»), darunter eine Zeile mit den Pfeilen ↶ ↷, «Feinjustieren» und «Optimal verteilen». Darunter wählst du die Ansicht: **Übersicht** (Standard), **Tabelle** (alle Antworten), **Liste** oder **Woche**.
- **Export:** Exportiert immer die Ansicht, die gerade offen ist: «Als Text kopieren», «Für Excel» (Übersicht und Woche als Raster mit den Tagen nebeneinander, die Tabelle mit allen Antworten, die Liste wie bisher), «Kalender» (.ics) und «Drucken / PDF» (breite Ansichten automatisch quer).
- **Für Fachpersonen:** Im Export-Menü (und auf der Karte der Fachperson unter «Feinjustieren») gibt es für jede Fachperson (SHP, DaZ, Logopädie …) eine eigene Zeile mit nur ihren Gesprächen: «PDF» (eine Seite mit ihren Terminen nach Tagen, beim Drucken «Als PDF sichern» wählen), «Kalender» (.ics nur mit ihren Gesprächen) und «Kopieren» (Text, z. B. für eine E-Mail). So kann jede Fachperson ihre eigene Übersicht bekommen.
- **Rückgängig und Wiederholen:** Die Pfeile ↶ ↷ oben (oder Ctrl+Z / Ctrl+Shift+Z, am Mac Cmd) gehen Schritt für Schritt durch deine Änderungen: Verschieben, Festlegen, Sperren, Optimal verteilen, Einstellungen. Neue Antworten der Eltern bleiben dabei erhalten. Nach dem Neuladen der Seite beginnt der Verlauf neu.
- **Speichern:** Jede Änderung wird nach einem kurzen Moment automatisch gespeichert; neben den Pfeilen steht «✓ gespeichert». Einen Speichern-Knopf braucht es nicht.
- **Übersicht und Verschieben:** Alle Tage nebeneinander, jeder Termin mit der zugeteilten Familie, freie Termine gestrichelt (mit «x könnten»), gesperrte schraffiert (die Legende steht darüber). Eine Familie auf einen anderen Termin ziehen, oder antippen und dann den neuen Termin antippen: Grün heisst «kann und ist frei», ⇄ heisst «tauschen». Nur diese Familie wird verschoben und festgelegt (📌); alle anderen bleiben. Was sich bewegt hat, ist kurz markiert. Jede Änderung lässt sich mit «Rückgängig» zurücknehmen.
- **Pop-up:** Einen freien Termin antippen öffnet direkt daneben ein kleines Fenster mit allen, die dort könnten (antippen verschiebt). Eine Uhrzeit antippen bietet «Termin sperren» bzw. «Ganzen Tag sperren» an.
- **Termine sperren:** Ein gesperrter Termin bleibt in der Übersicht schraffiert sichtbar, aber niemand wird dort eingeplant. Wer dort war, bekommt einen anderen Termin; alle anderen bleiben. Antippen und «Wieder freigeben» hebt die Sperre auf. Die Eltern sehen davon nichts (dafür gibt es «Termine ausblenden» in der Umfrage).
- **Stabile Verteilung:** Sobald du etwas festlegst, verschiebst, sperrst oder die Verteilung teilst (kopieren, Export, Nachrichten), bleibt sie, wie sie ist: Neue Antworten und weitere Änderungen verschieben nur, was wirklich nötig ist.
- **Optimal verteilen:** Verteilt alles, was nicht festgelegt ist, neu und möglichst gut, rund um deine festgelegten und verschobenen Termine (📌). Der Knopf zeigt vorher, was es bringt (z. B. «würde 7 Termine ändern: 1 Tag weniger»). Geht es nicht besser, steht «✓ Optimal verteilt». Danach bleibt die Verteilung wieder stabil.
- **Feinjustieren:** Tage «Möglichst wenige Tage» (Standard) oder «Gleichmässig auf die Tage» (ähnlich viele Gespräche an jedem Tag); «Wenn nötig»-Antworten verwenden; Schwierigkeitsgrad und gemeinsame Termine; Fachpersonen am Gespräch. Eine andere Tage-Einstellung verteilt sofort neu (Festgelegtes bleibt).
- **Feste Termine in der Tabelle:** In der Ansicht «Tabelle» lassen sich die Antworten der Eltern nicht ändern. Ein Feld mit Ja oder Wenn nötig antippen legt diesen Termin für die Familie fest (📌); SmartSlots sagt, wer dadurch verschoben wird oder warum es nicht geht. Nochmals antippen oder «Festlegung lösen» hebt es auf. Selbst erfasste Familien (z. B. Antwort per Telefon) bearbeitest du mit «✎ Antworten».
- **Termine ausblenden:** Ist dir etwas dazwischengekommen, bei «Umfrage bearbeiten» auf das Auge neben dem Termin tippen (oder «Tag ausblenden»), dann «Änderungen speichern». Die Teilnehmenden sehen den Termin nicht mehr, die Verteilung bzw. Auswertung lässt ihn weg. Die Antworten bleiben gespeichert; beim Einblenden ist alles wieder da. Beim Wochenplan heisst das «sperren». Eine Ergänzung in Supabase braucht es dafür nicht.
- **Wochenansicht und Kalender:** In der Verteilung zeigt **Woche** die Gespräche wie in einem Kalender. **Kalender** lädt eine .ics-Datei herunter: Doppelklick öffnet sie in Outlook oder Apple Kalender; in Google Kalender unter Einstellungen › Importieren.
- **Werkzeuge:** Nach dem Anmelden auf der Startseite das Werkzeug wählen (Terminfindung, Terminverteilung, Therapie-Stundenplan, Fachlehrpersonen-Stundenplan, Raum- und Hallenplan). Die Art der Umfrage ergibt sich daraus. SmartSlots von früher erscheinen automatisch beim passenden Werkzeug.
- **Fachlehrpersonen-Stundenplan (z. B. TTG):** 1 Schulzeiten (alle Lektionen dauern gleich lang, vorgegeben 45 Minuten; änderst du einen Beginn, rücken die späteren Lektionen mit, die Pausen bleiben; zwischen zwei Lektionen erscheint beim Darüberfahren «+ Lektion einfügen», auch davor und rund um den Mittag; der Mittag hat ein eigenes Feld für eine Bemerkung, die nur du siehst; freie Lektionen antippen), 2 Klassen (eintippen, mit Komma getrennt, oder eine Excel- oder CSV-Liste auf die Fläche ziehen bzw. «Liste auswählen»: eine Spalte «Klasse», auf Wunsch «Stufe»; dazu die Anzahl Doppel- und Einzellektionen pro Kind, pro Klasse änderbar), 3 Fachlehrpersonen mit Pensum; bei «Bearbeiten» eigene Klasse, Wunsch-Stufen, Zimmer und Zeiten. Erstellt eine Fachlehrperson den Plan selbst, geht der Link nur an die Klassenlehrpersonen; sonst «Die Fachlehrpersonen tragen ihre Angaben auch über den Link ein» ankreuzen. 4 Link erstellen und verschicken (wer für zwei Klassen antwortet, füllt ihn zweimal aus). 5 «Stundenplan berechnen». Eine Lektion antippen und ein grünes Feld wählen verschiebt sie von Hand; sie bleibt dann fest (📌), auch beim neuen Berechnen.
- **Raum- und Hallenplan:** Zuerst wählen, was geplant wird (Turnhallen, Gruppenräume, Bibliothek, Mehrzweckräume, Singsaal, andere oder verschiedene Räume), dann wie oben: Schulzeiten, Klassen mit der Anzahl Doppel- und Einzellektionen pro Woche, statt Fachlehrpersonen die Räume. Bei «Bearbeiten» eines Raums die Lektionen antippen, in denen er schon fest belegt ist. Über den Link geben die Lehrpersonen ihre Zeiten und einen Raumwunsch an; Doppel- und Einzellektionen legst du fest.
- **Was gilt:** Angaben aus dem Link gelten automatisch. Was du bei «Bearbeiten» änderst, geht vor (z. B. ein anderes Pensum); SmartSlots zeigt dann den Wert aus der Antwort daneben. Antworten mit einer Klasse, die in der Liste fehlt, lassen sich einer Klasse zuordnen oder als neue Klasse übernehmen.
- **Terminfindung:** Mögliche Termine vorschlagen und den Link an alle schicken. In der Auswertung beim passenden Termin «Festlegen» tippen: Die Teilnehmenden sehen ihn dann über denselben Link, auch wenn die Umfrage geschlossen ist. «Kalender (.ics)» trägt ihn in den eigenen Kalender ein.
- **Wochenplan (Stundenplan):** Auf der Startseite «Therapie-Stundenplan» wählen (ohne Konto beim Erstellen der Umfrage «Wochenplan»). Die Teilnehmenden (z. B. Lehrpersonen) geben pro Lektion «passt», «wenn's sein muss» oder «passt nicht» an und wie viele Lektionen sie brauchen.
- **Ohne Konto ausprobieren** bleibt möglich, mit einer CSV- oder Excel-Datei. Dann wird nichts gespeichert.
- **Abmelden** meldet nur diesen Browser ab.
