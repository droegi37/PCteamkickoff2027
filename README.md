# Team-Kickoff 2027 – Terminfindung People & Culture

Kleine Website, über die Lisa, Rebekka, Katrin und Nils ihre Verfügbarkeit für den Team-Kickoff 2027 angeben: ein ganzer Tag (9:00–17:00 Uhr) in der **Marienburg Monheim** für Strategie, Roadmap und Team-Themen. Zur Auswahl stehen 28 Termine (Mo–Fr, 4. Januar – 12. Februar 2027, KW 1–6). Jede Antwort kommt per E-Mail über Web3Forms.

Bewusst **nicht** im Angebot: Fr 01.01. (Neujahr), Do 04.02. (Weiberfastnacht), Mo 08.02. (Rosenmontag).

| Datei | Zweck |
|---|---|
| `index.html` | Die komplette Website (HTML, CSS, JavaScript in einer Datei) |
| `Auswertung_Team-Kickoff-2027.xlsx` | Auswertung mit automatischer Summe, Rang und Favorit |
| `img/` | Die 4 Fotos der Seite (verkleinert, frei lizenziert, siehe Hinweise) |

---

## 1. Anleitung: vom Code zum fertigen Link

Reihenfolge ist wichtig: Web3Forms verlangt beim Erzeugen des Keys die Website-Adresse. Deshalb **erst veröffentlichen (mit Platzhalter), dann Key erzeugen, dann Key einbauen.**

### A) Dateien auf `main` bringen
1. Die fertigen Dateien liegen auf dem Arbeits-Branch. Nach deiner Freigabe werden sie auf den Branch **`main`** gepusht. Vercel veröffentlicht nur, was auf `main` liegt.
2. Kontrolle auf GitHub: Im Repository oben links Branch **main** wählen. `index.html` muss direkt im Hauptordner liegen (nicht in einem Unterordner).

### B) Auf Vercel veröffentlichen (noch mit Platzhalter)
3. <https://vercel.com> öffnen und mit dem **GitHub-Konto** anmelden („Continue with GitHub“).
4. **Add New… → Project** wählen.
5. Bei „Import Git Repository“ das Repository des Kickoffs suchen und auf **Import** klicken. Fehlt es in der Liste: „Adjust GitHub App Permissions“ → Repository freigeben.
6. Einstellungen so lassen: **Framework Preset: Other**, Root Directory `./`, kein Build-Befehl nötig. Optional unter **Project Name** einen sprechenden Namen setzen, z. B. `pc-kickoff-2027`.
7. **Deploy** klicken. Nach ca. 30 Sekunden erscheint die Adresse, z. B. `https://pc-kickoff-2027.vercel.app`.
8. Link öffnen: Die Seite ist da. Absenden zeigt noch den Hinweis „Access Key ist noch nicht eingetragen“ – das ist richtig so.

### C) Web3Forms Access Key erzeugen
9. <https://web3forms.com> öffnen → **„Create your Access Key“**.
10. Die gleiche Empfänger-Adresse wie beim Team-Event eingeben und als Website-Adresse die **Vercel-Adresse aus Schritt 7** angeben.
11. Im Postfach die Mail von Web3Forms öffnen. Darin steht der **Access Key**, eine lange Zeichenkette wie `a1b2c3d4-e5f6-7890-abcd-ef1234567890`.
    Mail nicht da? Spam-Ordner prüfen. Firmen-Mailfilter halten Web3Forms-Mails manchmal zurück.

### D) Key einbauen
12. Den Key an Claude geben („Bitte Key … einbauen und auf main pushen“) **oder** selbst auf GitHub: `index.html` auf Branch `main` öffnen → Stift-Symbol (Edit).
13. Mit **Strg+F** (Mac: **Cmd+F**) nach `[ACCESS_KEY]` suchen. Du findest die Zeile:
    ```
    const ACCESS_KEY = "[ACCESS_KEY]";
    ```
14. Nur `[ACCESS_KEY]` ersetzen, inklusive der eckigen Klammern. Die Anführungszeichen bleiben stehen:
    ```
    const ACCESS_KEY = "a1b2c3d4-e5f6-7890-abcd-ef1234567890";
    ```
15. **Commit changes** (direkt auf `main`). Vercel veröffentlicht die neue Version automatisch nach ca. 30 Sekunden; der Link bleibt gleich. Kontrolle: Vercel-Dashboard → Projekt → **Deployments** → oberster Eintrag „Ready“.

### E) Link verschicken
16. Erst den Testplan (Abschnitt 3) durchgehen.
17. Den Link an Lisa, Rebekka und Katrin schicken (Mail oder Teams), z. B.:
    > Hallo ihr drei, hier geht's zur Terminfindung für unseren Team-Kickoff 2027 in der Marienburg Monheim: https://pc-kickoff-2027.vercel.app – bitte bis Fr, 11. Dezember eintragen. Danke! Nils

---

## 2. Auswertung

So sieht jede Mail aus (Betreff: **„Team-Kickoff 2027 – Antwort von Lisa“**):

```
Mo 04.01. | passt | 2
Di 05.01. | passt notfalls | 1
Mi 06.01. | passt nicht | 0
…
Summe: 29 Punkte (10× passt, 9× passt notfalls, 9× passt nicht)
Kommentar: Bitte Roadmap Q1 priorisieren
Zeitstempel: 08.12.2026, 14:01 Uhr
```

Schickt jemand mehrfach, gilt die Mail mit dem **jüngsten Zeitstempel**.

**Am einfachsten:** `Auswertung_Team-Kickoff-2027.xlsx` öffnen und die Punkte (letzte Zahl jeder Zeile) eintragen. Summe, Anzahl „passt nicht“, Rang und Favorit berechnet die Datei selbst, und der Favorit wird farbig hervorgehoben. Es sind nur 0, 1 oder 2 erlaubt.

**Vorlage zum Ausdrucken oder Abtippen:**

| Nr. | KW | Termin (9–17 Uhr) | Lisa | Rebekka | Katrin | Nils | Summe | Anzahl „passt nicht“ |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | Mo 04.01.2027 | | | | | | |
| 2 | 1 | Di 05.01.2027 | | | | | | |
| 3 | 1 | Mi 06.01.2027 | | | | | | |
| 4 | 1 | Do 07.01.2027 | | | | | | |
| 5 | 1 | Fr 08.01.2027 | | | | | | |
| 6 | 2 | Mo 11.01.2027 | | | | | | |
| 7 | 2 | Di 12.01.2027 | | | | | | |
| 8 | 2 | Mi 13.01.2027 | | | | | | |
| 9 | 2 | Do 14.01.2027 | | | | | | |
| 10 | 2 | Fr 15.01.2027 | | | | | | |
| 11 | 3 | Mo 18.01.2027 | | | | | | |
| 12 | 3 | Di 19.01.2027 | | | | | | |
| 13 | 3 | Mi 20.01.2027 | | | | | | |
| 14 | 3 | Do 21.01.2027 | | | | | | |
| 15 | 3 | Fr 22.01.2027 | | | | | | |
| 16 | 4 | Mo 25.01.2027 | | | | | | |
| 17 | 4 | Di 26.01.2027 | | | | | | |
| 18 | 4 | Mi 27.01.2027 | | | | | | |
| 19 | 4 | Do 28.01.2027 | | | | | | |
| 20 | 4 | Fr 29.01.2027 | | | | | | |
| 21 | 5 | Mo 01.02.2027 | | | | | | |
| 22 | 5 | Di 02.02.2027 | | | | | | |
| 23 | 5 | Mi 03.02.2027 | | | | | | |
| 24 | 5 | Fr 05.02.2027 | | | | | | |
| 25 | 6 | Di 09.02.2027 | | | | | | |
| 26 | 6 | Mi 10.02.2027 | | | | | | |
| 27 | 6 | Do 11.02.2027 | | | | | | |
| 28 | 6 | Fr 12.02.2027 | | | | | | |

**Regel für den Favoriten:**
1. Höchste Summe (maximal 8 Punkte)
2. Bei Gleichstand: der Termin mit den wenigsten „passt nicht“ (0 Punkte)
3. Bei weiterem Gleichstand: der frühere Termin

---

## 3. Testplan

| # | Was tun | Erwartetes Ergebnis |
|---|---|---|
| 1 | Vercel-Link öffnen (noch mit Platzhalter) | Titelbild (Burg im Winter), Einladung, 4 Info-Kärtchen, Abschnitt „Unser Ort“ mit 3 Fotos, 6 Wochen-Karten (KW 1–6) |
| 2 | Ohne Eingaben auf den Absenden-Button klicken | Rote Hinweisbox; Namensfeld und alle 28 Termine sind rot markiert |
| 3 | Namen wählen, bei KW 5 „Woche: passt nicht“ klicken | Alle 4 Tage der KW 5 werden auf „nicht“ gesetzt; Zähler zeigt 4 / 28 |
| 4 | KW 5 und KW 6 ansehen | Hinweise „Do 04.02. entfällt (Weiberfastnacht)“ und „Mo 08.02. entfällt (Rosenmontag)“ |
| 5 | Alle Termine bis auf einen ausfüllen, absenden | Unter dem Button „Antwort absenden“ steht „noch 1 Termin offen“; nur dieser Termin bleibt rot |
| 6 | Letzten Termin ausfüllen, absenden | Hinweis „Access Key ist noch nicht eingetragen“ (Beweis: Prüfung funktioniert) |
| 7 | Key einbauen (1D), nach „Ready“ in Vercel Seite neu laden | Seite lädt; Titelbild und 3 Fotos sind sichtbar |
| 8 | Als „Nils“ komplett ausfüllen, Kommentar „Test 1“, absenden | Bestätigung „Danke, Nils!“ erscheint, ohne Seitenwechsel |
| 9 | Postfach prüfen (ggf. Spam) | Mail mit Betreff „Team-Kickoff 2027 – Antwort von Nils“, 28 Zeilen, Summe, Kommentar, Zeitstempel |
| 10 | „Antwort ändern“ klicken, 1 Termin ändern, erneut absenden | Zweite Mail mit späterem Zeitstempel kommt an |
| 11 | Link auf dem **Smartphone** öffnen und einmal absenden | Karten untereinander, Buttons gut tippbar, Mail kommt an |
| 12 | Punkte aus Test-Mail in die Excel eintragen | Summe, Rang und Favorit erscheinen; Favorit ist hervorgehoben |
| 13 | Testmails löschen, Excel-Testwerte löschen, dann Link verschicken | Saubere Ausgangslage |

**Wenn keine Mail ankommt:** Spam-Ordner prüfen, den Key auf Tippfehler prüfen (ohne Leerzeichen, in Anführungszeichen), prüfen, ob die Vercel-Adresse bei Web3Forms hinterlegt ist, und im Web3Forms-Dashboard nachsehen. Hält der Firmen-Mailfilter Web3Forms-Mails zurück, testweise eine private Adresse für den Key nutzen.

**Änderung nicht sichtbar?** In Vercel unter *Deployments* prüfen, ob der neueste Eintrag „Ready“ ist, dann die Seite mit Strg+F5 (Mac: Cmd+Shift+R) neu laden.

---

## Hinweise

- **Bilder:** Fotos von Wikimedia Commons, verkleinert und im Ordner `img/` mitveröffentlicht (keine Abrufe von fremden Servern). Sie zeigen **vergleichbare Wasserburgen im Rheinland, nicht die Marienburg selbst**; das steht auch auf der Seite. Die Lizenzen verlangen die Nennung von Fotograf und Lizenz – das steht im Footer und am Titelbild und muss bei einem Austausch mitgepflegt werden.

  | Datei | Motiv | Fotograf | Lizenz | Quelle |
  |---|---|---|---|---|
  | `img/burg-satzvey-winter.jpg` | Burg Satzvey (Titelbild) | Thomas Hummel | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Burg_Satzvey_02.jpg) |
  | `img/haus-graven.jpg` | Haus Graven, Langenfeld | Lederstrumpf | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Haus_Graven.jpg) |
  | `img/schloss-paffendorf.jpg` | Schloss Paffendorf, Bergheim | Raimond Spekking | CC BY-SA 4.0 | [Commons](https://commons.wikimedia.org/wiki/File:Schloss_Paffendorf,_Bergheim-0184.jpg) |
  | `img/schloss-paffendorf-winter.jpg` | Schloss Paffendorf im Winter | Bert | CC BY 2.0 | [Commons](https://commons.wikimedia.org/wiki/File:SchlossPaffendorf.jpg) |

  Lädt ein Bild nicht, erscheint ein Farbverlauf in Morgenrot-Tönen.
- **Entwurf:** Die Seite merkt sich Eingaben im jeweiligen Browser. Wer die Seite erneut öffnet, findet seine letzten Angaben vor und kann sie direkt anpassen.
- **Kein Missbrauchsschutz per Login:** Jede Person mit dem Link kann für jeden Namen antworten. Für 4 Personen im Team ist das vertretbar; im Zweifel hilft der Zeitstempel.
- **Suchmaschinen:** Die Seite ist per `noindex` von Suchmaschinen ausgeschlossen.
- **Datenschutz:** Nach dem Kickoff die Mails löschen und das Vercel-Projekt unter *Settings → General → Delete Project* entfernen.
