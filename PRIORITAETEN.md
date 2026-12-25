# Prioritäten: Was aus den drei Cases folgt

Grundlage: [CASE.md](CASE.md) (ChatGPT) · [CASE_Claude.md](CASE_Claude.md) (Claude) · [PERSONAL_NOTES.md](PERSONAL_NOTES.md) (Jan)

## Die Kernidee

> **Einmal beschreiben, überall passend beraten.**

In der Aufgabenstellung verspricht CHECK24: „Unsere Kunden beschreiben einmalig ihr Projekt.“ Genau das klappt für Laien noch nicht. Die KI macht aus einer freien Beschreibung einen **Projektbrief**, den Suche, Angebote und Profil gemeinsam nutzen.

## Vergleich der drei Cases

| Idee | ChatGPT | Claude | Jan |
|---|:---:|:---:|:---:|
| Anliegen in Alltagssprache beschreiben | ✓ | teilweise | **✓ Schwerpunkt** |
| Angebote verständlich vergleichen | **✓ Schwerpunkt** | **✓ Schwerpunkt** | ✓ |
| Bewertungen passend zum Auftrag | ✓ | ✓ | nein |
| Foto als Eingabe | später | ✓ | ✓ |
| KI im Ablauf statt nur im Chatfenster | teilweise | teilweise | **✓** |
| MCP und WebMCP | nein | nein | **✓** |

## Prioritäten

| | Was | Warum an dieser Stelle |
|---|---|---|
| **1** | **Anliegen frei beschreiben** (Landingpage und Projektfragen) | Betrifft jeden Kunden und liefert die Angaben für alles Weitere |
| **2** | **Angebote passend erklären** (Ergebnisliste) | Alle drei Cases nennen es, und Sophie kann es heute nachweislich nicht |
| **3** | **Bewertungen zum Auftrag** (Profil) | Hilft bei der letzten Entscheidung, braucht aber genug passende Bewertungen |
| **Ausblick** | **Eigener Assistent über MCP und WebMCP** | Strategisch spannend, aber jenseits des gefragten Wegs und technisch früh |

### 1. Anliegen frei beschreiben

**Heute:** „Elektrik im Garten“ passt in keine Leistung. Bei der Wallbox kommen gar keine Fragen, dafür 89 Ergebnisse mit nur drei registrierten Betrieben.

**Künftig:** Der Kunde schreibt einen Satz. Die KI erkennt die Leistung, stellt höchstens drei einfache Fragen und zeigt den Projektbrief zur Bestätigung. „Weiß ich nicht“ ist immer erlaubt und wird zum Prüfpunkt für den Elektriker.

**Vorteil:** Kunden finden den richtigen Weg, Elektriker erhalten klarere Anfragen, CHECK24 verliert weniger Kunden am Einstieg.

### 2. Angebote passend erklären

**Heute:** Sophie kann die angezeigte Liste nicht lesen und Preisunterschiede nicht erklären.

**Künftig:** Eine Variante je Betrieb, passend zum Projektbrief. Direkt am Angebot steht, was passt, was fehlt und was zu klären ist. Dafür muss niemand einen Chat öffnen.

**Vorteil:** Kunden vergleichen gleichen Umfang statt nur Preise.

### 3. Bewertungen zum Auftrag

**Heute:** Die KI-Zusammenfassung beschreibt den ganzen Betrieb und nannte in vier geprüften Profilen keine Kritik.

**Künftig:** Lob und Kritik zur gesuchten Leistung, mit Anzahl und Link zu den Originalen.

**Vorteil:** Ehrlicheres Bild, mehr Vertrauen.

## Warum nicht mit dem Vergleich beginnen?

ChatGPT und Claude wollten dort starten. Ein guter Vergleich braucht aber zuerst die Anforderungen. Kennt CHECK24 drei Antworten zur Wallbox, fallen viele der mindestens 32 Varianten eines Betriebs von selbst weg.

**Wahrscheinliche Rückfrage im Interview:** „Das kann Sophie doch schon.“
**Antwort:** Ja, im Chat. Im normalen Ablauf fehlt es, und in der Liste hilft sie nicht weiter. Neu ist nicht der Chatbot, sondern dass der Kontext mitläuft.

## Was keine eigene Priorität ist

- **Foto:** Erweiterung von Priorität 1. Vorher eingeloggt prüfen, ob es den Upload schon gibt.
- **Sophie prominenter machen:** Kein Ziel für sich. Die Hilfe erscheint dort, wo die Frage entsteht.
- **Varianten bündeln:** Sinnvoll, braucht aber keine KI.

---

## Umsetzung als Live-Prototyp

**Umfang:** Eine durchgehende Geschichte, „Strom im Garten“, auf drei Bildschirmen.

| Bildschirm | Was man sieht | KI | Normaler Code |
|---|---|---|---|
| **1. Beschreiben** | Freitextfeld, drei Rückfragen, Projektbrief | Versteht Text, wählt Fragen | Prüft Pflichtangaben |
| **2. Vergleichen** | Drei bis fünf Angebote mit „Passt, weil“ und „Noch klären“ | Formuliert die Erklärung | Filtert und berechnet Preise |
| **3. Profil** | Bewertungen zum Auftrag mit Originalen | Ordnet Bewertungen zu, fasst zusammen | Zählt und verlinkt |

**Wichtigste Regel:** Die KI erfindet weder Preise noch Leistungen. Sie erklärt nur, was in den Daten steht.

**Technik:** Next.js auf Vercel. Die Claude API wird nur auf dem Server aufgerufen und liefert den Projektbrief in einem festen Datenformat.

**Für eine sichere Live-Demo:**
- API-Schlüssel nur als Umgebungsvariable in Vercel, nie im Browser oder auf GitHub
- Ausgabenlimit und Zugriffsschutz, damit niemand fremdes Guthaben verbraucht
- Gespeicherte Beispielantwort, falls Internet oder API ausfallen
- Erfundene Betriebe und Bewertungen, Hinweis „Konzept-Prototyp“, kein CHECK24-Logo
- Kein echter Versand, der Kontakt endet bei einer Vorschau

**Nicht einbauen:** Login, Videochat, MCP. **Falls Zeit bleibt:** Foto-Upload.

## Präsentation: fünf Folien

1. **Bestandsaufnahme:** Wo KI heute hilft und wo sie aufhört
2. **Problem:** „Strom im Garten“ und 89 Wallbox-Ergebnisse
3. **Lösung:** Der Projektbrief läuft durch alle drei Stationen, dann Live-Demo
4. **Vorteile und Test:** Kunde, Elektriker, CHECK24
5. **Ausblick:** Der eigene Assistent bringt den Projektbrief mit

**So würde ich Erfolg messen:** Mehr Kunden kommen vom Einstieg bis zur Anfrage. Zusätzlich beobachten: Wie oft korrigieren Kunden den Projektbrief?
