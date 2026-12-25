# Personal Notes: Meine Gedanken zum CHECK24 Profis Case

Jan, 25.12.2026 · Eigene Analyse aus Kundensicht, Beispiel „Elektrik im Garten“

## Worum es mir geht

Warum nutze ich CHECK24 Profis? Ich möchte einen standardisierten Ablauf, Angebote schnell vergleichen und direkt den Preis sehen. Einen Handwerker zu rufen ist immer eine Hürde und lästig. Genau das soll die Plattform abnehmen, und ich muss mich auch als Laie wohlfühlen.

**Mein Leitgedanke:** KI soll den vorhandenen Kontext nutzen, um Komplexität zu verringern. Der Weg bis zur Kontaktaufnahme soll so einfach wie möglich sein.

## 1. Landingpage: Ich finde mein Anliegen nicht wieder

**Problem:** Ich möchte im Garten Strom verlegen lassen. Als Laie weiß ich nicht, zu welcher Leistung das gehört, oder ob vielleicht der Gartenbauer zuständig ist.

**Idee:** Ein prominentes Suchfeld, in dem ich mein Vorhaben frei beschreibe und das mich intern zum richtigen Ansprechpartner führt. Es braucht kein KI-Branding.

<img src="screenshots/leistungen_1.png" width="260"> <img src="screenshots/leistungen_2.png" width="260">

**Am Rand, eher außerhalb des Cases:** Auf der allgemeinen Profis-Seite liefert „Elektrik im Garten“ keinen Treffer. Ich werde nicht einmal zu den Elektrikern geführt.

<img src="screenshots/suche_elektrik_im_garten.png" width="540">

## 2. Projektfragen: Ich habe Angst, falsch zu klicken

**Problem:** Die Optionen sind sehr spezifisch. Ob es sich um Starkstrom handelt, weiß ich nicht. Ich habe das Gefühl, im falschen Raster zu landen und dadurch Angebote nicht zu sehen. Gut ist, dass man nicht alles auswählen muss.

**Idee:** Wenn die Fragen bleiben, sollte KI direkt dort bei der Einordnung helfen. Aus „Ich möchte Elektrik in meinem Garten“ kann sie besser ableiten, was ich brauche, als ich selbst.

<img src="screenshots/projektfragen_kabel_leitungen.png" width="440">

## 3. Angebote und Profile: KI muss sie für mich lesen können

**Problem:** Ich habe Sophie gefragt, ob Elektro Velcani auch Arbeiten im Garten übernimmt. Sie konnte es nicht bestätigen und verwies mich auf das Profil. Ich muss also alle Angebote selbst durchsehen und verstehe nicht immer, was sie bedeuten.

**Idee:** KI greift auf die konkreten Angebote zu und sagt mir, was für mich relevant ist. Das ist wie bei einem Paper: Ich will nicht alles lesen, sondern wissen, ob es für mich passt.

<img src="screenshots/sophie_elektro_velcani.png" width="540">

## 4. Sophie: zu unscheinbar

**Problem:** Sophie sitzt unten rechts und wirkt wie ein normaler Chat-Assistent. Ich vermute, dass das wenig angenommen wird. Ich bin kein großer Fan davon, alles in Sophie zu packen, weil man schwer einschätzen kann, was sie kann.

**Idee:** Mehr Anstoß im richtigen Moment, zum Beispiel ein Hinweis am Angebot: „Frag, ob Elektro Velcani deinen Auftrag übernehmen kann.“

## 5. MCP und WebMCP: Der eigene Assistent übernimmt

**Ausgangspunkt:** Die Customer Journey beginnt künftig nicht auf CHECK24. Wenn mein Durchlauferhitzer kaputt ist, frage ich zuerst ChatGPT. Dort nenne ich die Typenbezeichnung und beantworte Rückfragen. Die Anforderungsanalyse ist damit schon gemacht. Dieser Kontext ist sehr wertvoll, liegt aber nicht bei CHECK24. Außerdem fühle ich mich im eigenen ChatGPT wohler als bei einem von tausend Website-Bots.

- **MCP:** CHECK24 ist bereits in ChatGPT vertreten. Profis könnte dort ergänzt werden, bis hin zur standardisierten Nachricht an den Betrieb.
- **WebMCP, mein Favorit:** Mein Assistent arbeitet direkt auf der Seite, wertet Angebote aus, geht bis zur Kontaktaufnahme und meldet sich, wenn es etwas Neues gibt. Persönliche Assistenten wie Dots oder Muse gehen in diese Richtung. Beides lässt sich verbinden.

**Offene Fragen:**
- Wie wird CHECK24 für Agenten sichtbar?
- Wie verhindert man, dass Agenten nur die Daten nutzen und den Betrieb dann außerhalb der Plattform kontaktieren?

## 6. Bilder und Video: zeigen statt beschreiben

- **Bilder:** Ich fotografiere meinen Sicherungskasten, wenn ich nicht weiß, was für einer es ist. Sophie oder mein eigener Assistent ordnet ihn ein. Heute bin ich auf Sprache angewiesen.
- **Zukunftsmusik:** Ich zeige den Mangel im Videochat mit einer KI. Mit meiner Erlaubnis wertet sie passende Ausschnitte aus.

---

## Anhang: Recherche von Claude zu diesen Notizen

*Nicht Teil von Jans Gedanken.*

| Punkt | Ergebnis | Belastbarkeit |
|---|---|---|
| **Sophie wird kaum genutzt** | Zu Sophie gibt es keine öffentlichen Zahlen. Allgemein: 0,84 Chats je 100 Shop-Besuche (Smartsupp, 2024). In Suche und Produktseiten eingebaut sollen es 6 % oder mehr sein (Alhena AI). [Quelle](https://builder.aws.com/content/3LFoNCtPZrpnTYmYxbuF5Eh1zA0/lift-conversational-commerce-engagement-past-1percent) | Richtung passt. Beide Zahlen stammen von Chat-Anbietern, die 6 % ohne offengelegte Methode. |
| **Kunden und Chatbots** | 62 % der Online-Shopper wünschen sich bei Problemen einen Menschen, 36 % einen Chatbot (Bitkom, 2025). [Quelle](https://www.it-daily.net/it-management/e-business/chatbot-vs-mensch) | Repräsentativ, betrifft aber Kundenservice, nicht Beratung. |
| **CHECK24 in ChatGPT** | App vorhanden, gelistet für Reisen, Reifen und mehr. [Quelle](https://www.getdrio.com/app-tracker/check24) | Handwerker werden dort nicht genannt. Eine Claude-Anbindung habe ich nicht gefunden. |
| **WebMCP** | Noch ein Chrome-Test, verlängert bis Chrome 162. Von Firefox und Safari gibt es kein Signal. [Quelle](https://groups.google.com/a/chromium.org/g/blink-dev/c/lkdLdy5VPoA/m/i7z0TIoUCQAJ) | Eher Ausblick als erster Schritt. |
| **Elektrik im Garten** | Die FAQ der Elektriker-Seite behandelt „Elektroarbeiten im Außenbereich“, in der Leistungsauswahl fehlt ein solcher Eintrag. | Selbst auf der Seite gesehen. |
