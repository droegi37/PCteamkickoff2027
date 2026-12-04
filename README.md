# Team-Event – Terminfindung People & Culture

Kleine Website, über die Lisa, Rebekka, Katrin und Nils ihre Verfügbarkeit für den Team-Abend (18 Termine, KW 46–51, jeweils ab 18:30 Uhr) angeben. Jede Antwort kommt per E-Mail über Web3Forms.

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette Website (HTML, CSS, JavaScript in einer Datei) |
| `Auswertung_Team-Event.xlsx` | Auswertung mit automatischer Summe, Rang und Favorit |

---

## 1. Anleitung: vom Code zum fertigen Link

### A) Web3Forms Access Key holen
1. <https://web3forms.com> öffnen.
2. Auf **„Create your Access Key“** klicken.
3. Die E-Mail-Adresse **n.derop@propertyexpert.de** eingeben und absenden. An diese Adresse gehen später alle Antworten.
4. Im Postfach die Mail von Web3Forms öffnen. Darin steht der **Access Key**, eine lange Zeichenkette wie `a1b2c3d4-e5f6-7890-abcd-ef1234567890`.
   Mail nicht da? Spam-Ordner prüfen. Firmen-Mailfilter halten Web3Forms-Mails manchmal zurück.

### B) Key in die Datei einfügen
5. `index.html` mit einem einfachen Texteditor öffnen (Windows: Rechtsklick → „Öffnen mit“ → **Editor**; Mac: **TextEdit**, vorher unter „Format“ → „In reinen Text umwandeln“).
6. Mit **Strg+F** (Mac: **Cmd+F**) nach `[ACCESS_KEY]` suchen. Du findest die Zeile:
   ```
   const ACCESS_KEY = "[ACCESS_KEY]";
   ```
7. Nur `[ACCESS_KEY]` ersetzen, inklusive der eckigen Klammern. Die Anführungszeichen bleiben stehen:
   ```
   const ACCESS_KEY = "a1b2c3d4-e5f6-7890-abcd-ef1234567890";
   ```
8. Speichern. Der Dateiname muss weiterhin **`index.html`** lauten (nicht `.txt`).

### C) Über Netlify Drop veröffentlichen
9. Auf dem Desktop einen neuen Ordner anlegen, z. B. `team-event`, und `index.html` hineinlegen.
10. <https://app.netlify.com/drop> öffnen.
11. Den **ganzen Ordner** per Drag & Drop auf die Fläche ziehen. Nach wenigen Sekunden erscheint ein Link wie `https://zufallsname-123.netlify.app`.
12. **Wichtig:** Ohne Konto wird die Seite nach ca. 1 Stunde wieder gelöscht. Deshalb über **„Claim site“** (oder vorher kostenlos registrieren, z. B. mit Google/E-Mail) die Seite dauerhaft sichern.
13. Optional: unter **Site configuration → Change site name** einen schöneren Namen wählen, z. B. `pc-teamabend-2026` → `https://pc-teamabend-2026.netlify.app`.
14. Später etwas ändern? Unter **Deploys** den geänderten Ordner erneut hineinziehen. Der Link bleibt gleich.

### D) Link verschicken
15. Erst den Testplan (Abschnitt 3) durchgehen.
16. Den Link an Lisa, Rebekka und Katrin schicken (Mail oder Teams), z. B.:
    > Hallo ihr drei, hier geht's zur Terminfindung für unseren Team-Abend: https://pc-teamabend-2026.netlify.app – bitte bis Do, 5. November eintragen. Danke! Nils

---

## 2. Auswertung

So sieht jede Mail aus (Betreff: **„Team-Event – Antwort von Lisa“**):

```
Di 10.11. | passt | 2
Mi 11.11. | passt notfalls | 1
Do 12.11. | passt nicht | 0
…
Summe: 17 Punkte (6× passt, 5× passt notfalls, 7× passt nicht)
Kommentar: Raclette wär schön!
Zeitstempel: 31.10.2026, 14:01 Uhr
```

Schickt jemand mehrfach, gilt die Mail mit dem **jüngsten Zeitstempel**.

**Am einfachsten:** `Auswertung_Team-Event.xlsx` öffnen und die Punkte (letzte Zahl jeder Zeile) eintragen. Summe, Anzahl „passt nicht“, Rang und Favorit berechnet die Datei selbst, und der Favorit wird farbig hervorgehoben.

**Vorlage zum Ausdrucken oder Abtippen:**

| Nr. | KW | Termin (ab 18:30) | Lisa | Rebekka | Katrin | Nils | Summe | Anzahl „passt nicht“ |
|---|---|---|---|---|---|---|---|---|
| 1 | 46 | Di 10.11.2026 | | | | | | |
| 2 | 46 | Mi 11.11.2026 | | | | | | |
| 3 | 46 | Do 12.11.2026 | | | | | | |
| 4 | 47 | Di 17.11.2026 | | | | | | |
| 5 | 47 | Mi 18.11.2026 | | | | | | |
| 6 | 47 | Do 19.11.2026 | | | | | | |
| 7 | 48 | Di 24.11.2026 | | | | | | |
| 8 | 48 | Mi 25.11.2026 | | | | | | |
| 9 | 48 | Do 26.11.2026 | | | | | | |
| 10 | 49 | Di 01.12.2026 | | | | | | |
| 11 | 49 | Mi 02.12.2026 | | | | | | |
| 12 | 49 | Do 03.12.2026 | | | | | | |
| 13 | 50 | Di 08.12.2026 | | | | | | |
| 14 | 50 | Mi 09.12.2026 | | | | | | |
| 15 | 50 | Do 10.12.2026 | | | | | | |
| 16 | 51 | Di 15.12.2026 | | | | | | |
| 17 | 51 | Mi 16.12.2026 | | | | | | |
| 18 | 51 | Do 17.12.2026 | | | | | | |

**Regel für den Favoriten:**
1. Höchste Summe (maximal 8 Punkte)
2. Bei Gleichstand: der Termin mit den wenigsten „passt nicht“ (0 Punkte)
3. Bei weiterem Gleichstand: der frühere Termin

---

## 3. Testplan

| # | Was tun | Erwartetes Ergebnis |
|---|---|---|
| 1 | `index.html` **vor** dem Einfügen des Keys per Doppelklick im Browser öffnen | Seite mit Titelbild, Einladung, 6 Wochen-Karten erscheint |
| 2 | Ohne Eingaben auf den Absenden-Button klicken | Rote Hinweisbox; Namensfeld und alle 18 Termine sind rot markiert |
| 3 | Namen wählen, bei KW 46 „Woche: passt nicht“ klicken | Alle 3 Tage der KW 46 werden auf „nicht“ gesetzt; Zähler zeigt 3 / 18 |
| 4 | Alle Termine bis auf einen ausfüllen, absenden | Button zeigt „Noch 1 Termin offen“; nur dieser Termin bleibt rot |
| 5 | Letzten Termin ausfüllen, absenden | Hinweis „Access Key ist noch nicht eingetragen“ (Beweis: Prüfung funktioniert) |
| 6 | Key einfügen, auf Netlify hochladen, Link öffnen | Seite lädt; Titelbild und 3 Bilder sind sichtbar |
| 7 | Als „Nils“ komplett ausfüllen, Kommentar „Test 1“, absenden | Dankeseite „Danke, Nils!“ erscheint, ohne Seitenwechsel |
| 8 | Postfach n.derop@propertyexpert.de prüfen (ggf. Spam) | Mail mit Betreff „Team-Event – Antwort von Nils“, 18 Zeilen, Summe, Kommentar, Zeitstempel |
| 9 | „Antwort ändern“ klicken, 1 Termin ändern, erneut absenden | Zweite Mail mit späterem Zeitstempel kommt an |
| 10 | Link auf dem **Smartphone** öffnen und einmal absenden | Karten untereinander, Buttons gut tippbar, Mail kommt an |
| 11 | Testmails löschen, dann Link verschicken | Saubere Ausgangslage |

**Wenn keine Mail ankommt:** Spam-Ordner prüfen, den Key auf Tippfehler prüfen (ohne Leerzeichen, in Anführungszeichen) und im Web3Forms-Dashboard nachsehen. Hält der Firmen-Mailfilter Web3Forms-Mails zurück, testweise eine private Adresse für den Key nutzen.

---

## Hinweise

- **Bilder:** Unsplash-Fotos (Unsplash-Lizenz) werden direkt von `images.unsplash.com` geladen. Lädt ein Bild nicht, erscheint stattdessen ein warmer Farbverlauf. Austauschen: in `index.html` die Adresse `https://images.unsplash.com/photo-…` durch die eines anderen Unsplash-Fotos ersetzen (auf unsplash.com Foto öffnen → Rechtsklick auf das Bild → „Bildadresse kopieren“).
- **Entwurf:** Die Seite merkt sich Eingaben im jeweiligen Browser. Wer die Seite erneut öffnet, findet seine letzten Angaben vor und kann sie direkt anpassen.
- **Kein Missbrauchsschutz per Login:** Jede Person mit dem Link kann für jeden Namen antworten. Für 4 Personen im Team ist das vertretbar; im Zweifel hilft der Zeitstempel.
- **Datenschutz:** Nach dem Event die Mails löschen und die Netlify-Seite unter *Site configuration → Delete site* entfernen.
