# Prioritäten: KI bei CHECK24 Profis, Service „Elektriker“

> **Der Kunde beschreibt oder zeigt sein Anliegen einmal. Die KI erklärt ihm, welches Angebot dazu passt.** Auf CHECK24 und später auch in seinem eigenen Assistenten.

## Auf einen Blick

| | Was | Rolle | Vorteil für den Kunden |
|---|---|---|---|
| **1** | **Angebote verstehen und vergleichen**, in Liste und Profil | Hauptidee | Weiß, welches Angebot passt und warum |
| **2** | **Anliegen in Alltagssprache beschreiben**, auch in der normalen Suche | Voraussetzung | Findet das Richtige ohne Fachbegriffe |
| **3** | **Foto als Eingabe** | Zweiter Eingabeweg zu 2 | Zeigt, was er nicht benennen kann |
| **4** | **MCP und WebMCP** | Ausblick | Der eigene Assistent vergleicht und fragt an |

**Gestaltungsprinzip für alles:** KI steckt im Ablauf, nicht nur im Chatfenster.

**Reihenfolge:** Der Vergleich ist am wichtigsten. Im Ablauf kommt die Beschreibung zuerst, weil der Vergleich die Anforderungen braucht.

## Durchgehendes Beispiel

> „Ich hätte gern eine Steckdose und Licht hinten im Garten.“

Dafür ist ein Elektriker zuständig. Als Laie findet man es aber schwer: Steckdose und Licht gehören zu „Lampen, Lichtschalter und Steckdosen“, die Leitung zu „Strom und Verkabelung“. „Leitung im Außenbereich“ taucht erst in den Projektfragen auf.

## 1. Angebote verstehen und vergleichen

**Heute:** Die Wallbox-Suche zeigte 89 Ergebnisse, aber nur drei registrierte Betriebe, einen davon mit mindestens 32 Varianten. Sophie konnte weder die Liste noch das geöffnete Profil lesen.

**Künftig in der Liste:** Direkt am Angebot steht, was passt, was fehlt und was noch zu klären ist.

> **Passt:** Leitung und Steckdose sind enthalten. **Noch klären:** Wer hebt den Graben aus?

**Künftig im Profil:** Der Kunde stellt Fragen zum Betrieb und erhält Antworten mit Beleg.
- „Hat er schon Wallboxen installiert?“
- „Was sagen die Bewertungen, auch die kritischen?“
- „Ist das das richtige Angebot für mich?“

**Vorteil:** Kunden vergleichen gleichen Umfang statt nur Preise. Elektriker erhalten besser passende Anfragen. CHECK24 erfährt, was Kunden brauchen und woran sie zögern, und kann Anfragen mit Einwilligung gezielter vermitteln.

## 2. Anliegen in Alltagssprache beschreiben

**Heute:** Freie Beschreibung funktioniert nur im Chat mit Sophie. Suche und Projektfragen bestehen aus festen Kategorien.

**Künftig:** Das Suchfeld versteht ganze Sätze. Die KI wählt die Leistung, stellt höchstens drei einfache Fragen und zeigt eine kurze Zusammenfassung zur Bestätigung. „Weiß ich nicht“ ist erlaubt und wird zum Prüfpunkt für den Elektriker.

**Vorteil:** Weniger Abbrüche am Einstieg, klarere Anfragen, bessere Grundlage für den Vergleich.

## 3. Foto als Eingabe

**Künftig:** Der Kunde fotografiert zum Beispiel seinen Sicherungskasten. Die KI schlägt Angaben vor, der Kunde bestätigt sie. Eine Ferndiagnose gibt sie nicht.

**Vorteil:** Weniger Rückfragen, auch ohne Fachwissen.

**Noch prüfen:** Gibt es eingeloggt schon einen Foto-Upload?

## 4. Ausblick: MCP und WebMCP

**Warum:** Viele beginnen künftig bei ihrem eigenen Assistenten. Dort liegt der Kontext schon vor. CHECK24 hat Preise, geprüfte Profile und verifizierte Bewertungen an einem Ort und wäre damit eine gute Quelle für Vergleiche.

**Wie:** Der Vergleich darf nach außen, die Kontaktaufnahme läuft weiter über CHECK24 und nur mit Bestätigung des Kunden.

**Stand:** CHECK24 hat bereits eine App in ChatGPT. WebMCP wird in Chrome noch getestet.

## Wahrscheinliche Rückfragen

| Frage | Antwort |
|---|---|
| „Das kann Sophie doch schon.“ | Im Chat ja. In der normalen Suche fehlt es, und die sichtbaren Angebote kennt sie nicht. |
| „Braucht das KI?“ | Varianten bündeln nicht. Freie Sprache verstehen und Unterschiede erklären schon. |
| „Warum Daten an fremde Assistenten geben?“ | Sonst vergleichen sie anderswo. Die Anfrage bleibt bei CHECK24. |

## Umsetzung

**Präsentation:** Bestandsaufnahme, Problem, Lösung mit Live-Demo, Vorteile und Test, Ausblick.

**Prototyp mit Claude API auf Vercel:**

| Teil | Umfang |
|---|---|
| Angebote vergleichen, Fragen im Profil | Bauen |
| Anliegen beschreiben | Bauen |
| Foto | Ergänzen, sobald beides stabil läuft |
| MCP und WebMCP | Nur auf der Folie |

- Claude versteht und erklärt. Normaler Code filtert und rechnet, damit keine Preise erfunden werden.
- API-Schlüssel nur auf dem Server, mit Ausgabenlimit und Zugriffsschutz.
- Erfundene Betriebe, Hinweis „Konzept-Prototyp“, kein CHECK24-Logo, kein echter Versand.
- Gespeicherte Beispielantwort, falls live etwas ausfällt.
