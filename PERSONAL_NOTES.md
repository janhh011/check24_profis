# Personal Notes: Wo würde ich KI einsetzen?

Jan · Beispiel aus dem Test: **„Ich möchte in meinem Garten Strom verlegen lassen.“**

> **Mein Leitgedanke:** KI nutzt den vorhandenen Kontext, um Komplexität zu verringern. Bis zur Kontaktaufnahme soll es so einfach wie möglich sein, auch für Laien.

## Auf einen Blick

| | Wo | Was mich stört | Meine Idee |
|---|---|---|---|
| **1** | Landingpage | Keine Kategorie passt zu meinem Anliegen | Freie Suche, die mich richtig zuordnet |
| **2** | Projektfragen | Zu fachlich, Angst vor dem falschen Klick | KI hilft direkt bei der Einordnung |
| **3** | Angebote und Profil | Ich muss alles selbst durchlesen | KI liest die Angebote und sagt, was passt |
| **4** | Sophie | Unscheinbar, Fähigkeiten unklar | Hinweise im passenden Moment |
| **5** | Eigener Assistent | Mein Kontext liegt in ChatGPT, nicht bei CHECK24 | Anbindung über MCP und WebMCP |
| **6** | Eingabe | Ich bin auf Sprache angewiesen | Fotos, später Video |

**Was ich von CHECK24 Profis erwarte:** standardisierter Ablauf, schneller Vergleich, direkt sichtbarer Preis. Einen Handwerker zu rufen ist lästig, genau das soll die Plattform abnehmen.

---

## 1. Landingpage: Wo gehört mein Anliegen hin?

**Beobachtung**
- „Elektrik im Garten“ passt für mich als Laien in keine der Leistungen.
- Ich weiß nicht einmal, ob der Elektriker oder der Gartenbauer zuständig ist.

**Idee**
- Ein prominentes Suchfeld, in dem ich mein Vorhaben frei beschreibe.
- Die KI ordnet im Hintergrund zu. Ein KI-Branding braucht es nicht.

<img src="screenshots/leistungen_1.png" width="240"> <img src="screenshots/leistungen_2.png" width="240">

*Am Rand, eher außerhalb des Cases: Auf der allgemeinen Profis-Seite gibt es für „Elektrik im Garten“ gar keinen Treffer.*

<img src="screenshots/suche_elektrik_im_garten.png" width="480">

## 2. Projektfragen: Klicke ich hier richtig?

**Beobachtung**
- Die Optionen sind sehr spezifisch. Ob es um Starkstrom geht, weiß ich nicht.
- Ich habe das Gefühl, im falschen Raster zu landen und Angebote zu verpassen.
- Gut: Man muss nicht alles auswählen.

**Idee**
- Ich beschreibe mein Vorhaben, die KI leitet die passenden Antworten ab.
- Rückfragen kann ich direkt an dieser Stelle stellen.

<img src="screenshots/projektfragen_kabel_leitungen.png" width="380">

## 3. Angebote und Profil: Passt dieser Betrieb zu mir?

**Beobachtung**
- Sophie konnte nicht sagen, ob Elektro Velcani auch im Garten arbeitet, und verwies auf das Profil.
- Ich muss alle Angebote selbst durchsehen und verstehe nicht immer, was sie bedeuten.

**Idee**
- Die KI greift auf die konkreten Angebote zu und zeigt, was für mich relevant ist.
- Wie bei einem Paper: Ich will nicht alles lesen, sondern wissen, ob es für mich passt.

<img src="screenshots/sophie_elektro_velcani.png" width="480">

## 4. Sophie: Wann hilft sie mir?

**Beobachtung**
- Sie sitzt unten rechts und wirkt wie ein normaler Chat-Assistent.
- Was sie kann, lässt sich schwer einschätzen. Ich würde deshalb nicht alles in Sophie packen.

**Idee**
- Ein Hinweis direkt am Angebot: „Frag, ob Elektro Velcani deinen Auftrag übernehmen kann.“

## 5. MCP und WebMCP: Mein Assistent übernimmt

**Beobachtung**
- Ist mein Durchlauferhitzer kaputt, frage ich zuerst ChatGPT.
- Nach Typenbezeichnung und Rückfragen ist die Anforderungsanalyse dort schon fertig.
- Im eigenen ChatGPT fühle ich mich wohler als bei einem von tausend Website-Bots.

**Idee**

| MCP | WebMCP (mein Favorit) |
|---|---|
| CHECK24 ist schon in ChatGPT, Profis kommt dazu | Mein Assistent arbeitet direkt auf der Seite |
| Standardisierte Nachricht an den Betrieb | Wertet Angebote aus, geht bis zur Kontaktaufnahme und meldet sich wieder |

Persönliche Assistenten wie **ChatGPT Dots, Meta Muse und n8n Nod** gehen in diese Richtung. MCP und WebMCP lassen sich verbinden.

**Offene Fragen**
- Wie wird CHECK24 für Agenten sichtbar?
- Wie verhindert man, dass Agenten nur die Daten nutzen und den Betrieb außerhalb der Plattform kontaktieren?

## 6. Bilder und Video: Zeigen statt beschreiben

- **Foto:** Ich fotografiere meinen Sicherungskasten, die KI ordnet ihn ein. Das geht über Sophie oder meinen eigenen Assistenten.
- **Zukunftsmusik:** Ich zeige den Mangel im Videochat. Mit meiner Erlaubnis wertet die KI passende Ausschnitte aus.

---

<details>
<summary><b>Anhang: Recherche von Claude</b> (nicht Teil meiner Gedanken, zum Aufklappen)</summary>

| Punkt | Ergebnis | Belastbarkeit |
|---|---|---|
| **Sophie wird kaum genutzt** | Zu Sophie gibt es keine öffentlichen Zahlen. Allgemein: 0,84 Chats je 100 Shop-Besuche (Smartsupp, 2024). In Suche und Produktseiten eingebaut sollen es 6 % oder mehr sein (Alhena AI). [Quelle](https://builder.aws.com/content/3LFoNCtPZrpnTYmYxbuF5Eh1zA0/lift-conversational-commerce-engagement-past-1percent) | Richtung passt. Beide Zahlen stammen von Chat-Anbietern, die 6 % ohne offengelegte Methode. |
| **Kunden und Chatbots** | 62 % der Online-Shopper wünschen sich bei Problemen einen Menschen, 36 % einen Chatbot (Bitkom, 2025). [Quelle](https://www.it-daily.net/it-management/e-business/chatbot-vs-mensch) | Repräsentativ, betrifft aber Kundenservice, nicht Beratung. |
| **CHECK24 in ChatGPT** | App vorhanden, gelistet für Reisen, Reifen und mehr. [Quelle](https://www.getdrio.com/app-tracker/check24) | Handwerker werden dort nicht genannt. Eine Claude-Anbindung habe ich nicht gefunden. |
| **WebMCP** | Noch ein Chrome-Test, verlängert bis Chrome 162. Von Firefox und Safari gibt es kein Signal. [Quelle](https://groups.google.com/a/chromium.org/g/blink-dev/c/lkdLdy5VPoA/m/i7z0TIoUCQAJ) | Eher Ausblick als erster Schritt. |
| **Elektrik im Garten** | Die FAQ der Elektriker-Seite behandelt „Elektroarbeiten im Außenbereich“, in der Leistungsauswahl fehlt ein solcher Eintrag. | Selbst auf der Seite gesehen. |
| **n8n Nod** | Quelloffener persönlicher Assistent von n8n Labs, seit 10.11.2026 als Forschungsvorschau verfügbar. [Quelle](https://www.dsebastien.net/nod-ai/) | Experiment, kein fertiges Produkt. |

</details>
