# Vorgaben: Lernpaket für die App „Sprachenlernen“

Du erstellst ein Lernpaket für eine Android-App. Halte dich genau an diese Vorgaben. Die App liest die Dateien maschinell ein: Abweichungen führen dazu, dass Dateien oder Zeilen nicht übernommen werden.

## 0. Auftrag (vom Nutzer auszufüllen)

- Stufe / Paketname: **Stufe 3**
- Niveau: **B1/B2** (Stufe 1: A1/A2, Stufe 2: A2/B1, Stufe 3: B1/B2, Stufe 4: C1)
- Fremdsprache: **Spanisch** (Sprachcode `es`), Muttersprache: **Deutsch** (`de`)
- Themen der Kapitel: **(hier eintragen, z. B. 5 Themen)**
- Figuren und Rahmen: **(hier eintragen oder eine bisherige Geschichte anhängen)**

Ist etwas davon leer, frage zuerst nach und erfinde es nicht.

## 1. Was ins Paket gehört

Ein Paket ist eine ZIP-Datei. Ihr Name wird in der App zum Namen der Gruppe, also `Stufe 3.zip`.

Für Stufe N mit 5 Kapiteln sind es diese 13 Dateien (alle direkt in der ZIP, `N` ersetzen):

| Datei | Inhalt |
|---|---|
| `stufeN_geschichten.md` | die Geschichten in der Fremdsprache |
| `stufeN_geschichten_deutsch.md` | dieselben Geschichten auf Deutsch |
| `stufeN_grundwortschatz.csv` | Grundwortschatz der Stufe, 70–80 Karten in etwa 8 Themen |
| `stufeN_kapitel-K_thema_wortschatz.csv` | je Kapitel etwa 12 Vokabelkarten |
| `stufeN_kapitel-K_thema_fragen.csv` | je Kapitel etwa 8 Fragen zum Text |

- `K` ist die Kapitelnummer, `thema` ein kurzes Stichwort in Kleinbuchstaben mit Bindestrichen, ohne Umlaute.
- Die Übersetzung heißt **exakt** wie der Text, mit `_deutsch` am Ende.
- Keine weiteren Dateien (kein PDF, keine Bilder, keine Erläuterungen).

## 2. Geschichten (`.md`)

- Jedes Kapitel beginnt mit **einer** Überschrift mit genau einem `#`, z. B. `# Capítulo 1: …`. Keine weiteren Überschriften, kein Gesamttitel davor.
- Absätze sind durch **eine Leerzeile** getrennt. Ein Absatz steht in **einer** Zeile.
- Wörtliche Rede steht im selben Absatz, nicht in eigenen Zeilen.
- Geschichten ohne Aufzählungen. Für Anleitungen gehen nummerierte Absätze (`1. `) und Aufzählungspunkte (`- `, ab App 3.0), je ein eigener Absatz. Keine Trennlinien `---`, keine Fettschrift.
- Je Kapitel 5–7 Absätze mit je 2–5 Sätzen, dem Niveau angepasst.

### Übersetzung (`…_deutsch.md`)

Die App ordnet Absatz für Absatz der Reihe nach zu. Deshalb gilt:

- **gleich viele Kapitel** in derselben Reihenfolge,
- **in jedem Kapitel gleich viele Absätze** wie im Original,
- Absätze nie zusammenlegen oder teilen.

## 3. Karten (`.csv`)

Allgemein:

- Trennzeichen ist das **Semikolon** `;`, Zeichensatz **UTF-8**.
- Erste Zeile ist die Kopfzeile, genau wie unten.
- Enthält ein Feld ein Semikolon oder ein Anführungszeichen, steht das ganze Feld in `"…"`, und Anführungszeichen darin werden verdoppelt (`""`).
- Kein Feld enthält einen Zeilenumbruch.
- Jede `ID` ist im ganzen Paket **einmalig** und bleibt bei späteren Fassungen gleich (sonst geht der Lernstand verloren).

### 3.1 Vokabeln und Grundwortschatz

Kopfzeile:

```
ID;Sammlung;Thema;Frage;Antwort A;Erklärung;Sprache;Sprache Antwort;Richtung
```

| Spalte | Inhalt |
|---|---|
| ID | Grundwortschatz `S3-GW-001`, Kapitelwortschatz `S3-K01-V-01` |
| Sammlung | `Stufe 3 – Grundwortschatz` bzw. `Stufe 3 – Kap. 1: Thema (Wortschatz)` |
| Thema | Untergruppe, z. B. `Wohnen & Nachbarschaft` |
| Frage | Wort oder Wendung in der Fremdsprache (Nomen mit Artikel) |
| Antwort A | deutsche Bedeutung. Mehrere gültige Fassungen mit ` / ` trennen |
| Erklärung | kurzer Hinweis oder Beispiel; wird erst nach der Antwort gezeigt |
| Sprache | `es` |
| Sprache Antwort | `de` |
| Richtung | `beide` |

Die App prüft die Aussprache, indem sie das Gesprochene mit dem Text vergleicht. Deshalb: **keine Klammern, Abkürzungen oder Grammatikangaben** in `Frage` und `Antwort A`. So etwas gehört in `Erklärung`.

Beispiel:

```
ID;Sammlung;Thema;Frage;Antwort A;Erklärung;Sprache;Sprache Antwort;Richtung
S3-GW-001;Stufe 3 – Grundwortschatz;Alltag;madrugar;früh aufstehen;Clara muss unter der Woche früh raus. (Kap. 1);es;de;beide
```

### 3.2 Fragen zum Text

Kopfzeile:

```
ID;Sammlung;Thema;Frage;Antwort A;Antwort B;Antwort C;Antwort D;Richtig;Kernbegriff;Erklärung;Hinweis;Sprache;Sprache Antwort;Richtung
```

| Spalte | Inhalt |
|---|---|
| ID | `S3-K01-A-01` |
| Sammlung | `Stufe 3 – Kap. 1: Titel des Kapitels` |
| Thema | `Verständnisfragen (antippen)` oder `Antworten sprechen` |
| Frage | Frage in der Fremdsprache |
| Antwort A–D | Antworten in der Fremdsprache |
| Richtig | `A`, `B`, `C` oder `D` |
| Kernbegriff, Hinweis, Richtung | leer lassen |
| Erklärung | `Im Text: …` mit der belegenden Stelle |
| Sprache, Sprache Antwort | `es` |

Zwei Arten je Kapitel:

- **Verständnisfragen (antippen):** etwa 5 Karten mit 3 Antworten (A–C), `Richtig` ausgefüllt. Die richtige Antwort auf A, B und C verteilen; alle Antworten ähnlich lang.
- **Antworten sprechen:** etwa 3 Karten mit **nur** `Antwort A` (ein kurzer Satz), `Richtig` leer.

Beispiel:

```
ID;Sammlung;Thema;Frage;Antwort A;Antwort B;Antwort C;Antwort D;Richtig;Kernbegriff;Erklärung;Hinweis;Sprache;Sprache Antwort;Richtung
S3-K01-A-01;Stufe 3 – Kap. 1: El primer día;Verständnisfragen (antippen);¿Cuándo se levanta Clara?;A las cinco.;A las seis y media.;A las ocho.;;B;;Im Text: me despierto a las seis y media.;;es;es;
S3-K01-S-01;Stufe 3 – Kap. 1: El primer día;Antworten sprechen;¿Cómo va Clara al trabajo?;Va en bicicleta.;;;;;;Im Text: cojo mi bicicleta.;;es;es;
```

## 4. Lieferung

1. Wenn du Dateien erzeugen kannst: liefere **eine ZIP-Datei** `Stufe N.zip` mit allen Dateien.
2. Wenn nicht: liefere jede Datei **einzeln** in einem eigenen Codeblock, davor eine Zeile mit dem genauen Dateinamen. Kürze nichts ab und schreibe nie „usw.“ statt Zeilen. Reicht der Platz nicht, liefere in mehreren Antworten, Kapitel für Kapitel. Der Nutzer speichert die Dateien als UTF-8 in einen Ordner `Stufe N` und komprimiert ihn.

## 5. Prüfe vor der Abgabe

- [ ] Alle Dateinamen wie in Abschnitt 1
- [ ] Original und Übersetzung: je Kapitel gleiche Absatzzahl (zähle nach und nenne die Zahlen)
- [ ] Jede CSV-Zeile hat so viele Felder wie die Kopfzeile
- [ ] Alle IDs einmalig
- [ ] Bei Auswahlfragen zeigt `Richtig` auf eine ausgefüllte Antwort
- [ ] Antworten auf die Fragen stehen wirklich im Text
- [ ] Rechtschreibung mit Akzenten und `¿ ¡`
