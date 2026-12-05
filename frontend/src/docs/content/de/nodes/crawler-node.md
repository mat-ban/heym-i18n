# Crawler-Knoten

Der **Crawler-Knoten** scrapt Webseiten mit FlareSolverr und optionaler HTML-Extraktion über CSS-Selektoren. Verwenden Sie ihn für Web-Scraping und Inhaltsextraktion.

## Übersicht

| Eigenschaft | Wert |
|---|---|
| Eingänge | 1 |
| Ausgänge | 1 |
| Ausgabe | `$nodeLabel.html`, `$nodeLabel.url`, `$nodeLabel.status` und `$nodeLabel.extracted` im Modus `extract` |

## Parameter

| Parameter | Typ | Beschreibung |
|---|---|---|
| `credentialId` | UUID | FlareSolverr-Anmeldedaten aus [Anmeldedaten](../tabs/credentials-tab.md) |
| `crawlerUrl` | expression | Zu scrapende URL (unterstützt Ausdrücke) |
| `crawlerWaitSeconds` | number | Wartezeit in Sekunden vor dem Scraping (Standard: 0) |
| `crawlerMaxTimeout` | number | Maximales Timeout in ms (Standard: 60000) |
| `crawlerMode` | string | `"basic"` gibt das HTML der Seite zurück; `"extract"` führt zusätzlich `crawlerSelectors` aus (Standard: `"basic"`) |
| `crawlerSelectors` | array | Nur im Modus `extract`. Jeder: `{ name, selector, attributes? }`; ein Selektor ohne `name` wird übersprungen |

## Beispiel

```json
{
  "type": "crawler",
  "data": {
    "label": "scrapePage",
    "credentialId": "flaresolverr-credential-uuid",
    "crawlerUrl": "$userInput.body.url",
    "crawlerWaitSeconds": 2,
    "crawlerMode": "extract",
    "crawlerSelectors": [
      { "name": "title", "selector": "h1" },
      { "name": "links", "selector": "a.post-link", "attributes": ["href"] }
    ]
  }
}
```

`$scrapePage.extracted.title` ist eine Liste mit einem `{"text": ...}`-Objekt pro passendem Element, und jedes Element von `$scrapePage.extracted.links` enthält zusätzlich sein `href`. `$scrapePage.html` enthält in beiden Modi das HTML der Seite.

## Egress-Sicherheit

- Die in den Anmeldedaten gespeicherte FlareSolverr-URL muss `http://` oder `https://` verwenden und darf nicht zu einer link-lokalen oder Cloud-Metadaten-Adresse auflösen. Die abgelehnte Menge ist `169.254.0.0/16`, `fe80::/10`, die IPv6-Metadaten-Adressen von Alibaba Cloud und AWS sowie die IPv6-Übergangsformen, die eine davon transportieren können. Es handelt sich um eine Liste bekannter Endpunkte, nicht um eine Garantie für jeden Anbieter.
- Loopback- und private Adressen sind absichtlich erlaubt, damit die dokumentierte Einrichtung mit `http://localhost:8191` und Compose-Dienstnamen wie `http://flaresolverr:8191` weiter funktionieren. Die Konsequenz ist, dass dieses Feld auch auf jeden anderen Dienst zeigen kann, den das Backend über diese Adressen erreicht, und die Antwort kommt in der Ausgabe des Knotens zurück. Das Teilen von Anmeldedaten verhindert dies nicht: Jeder angemeldete Benutzer kann eigene FlareSolverr-Anmeldedaten erstellen, sodass das Vorenthalten vorhandener Anmeldedaten nichts ändert. Wirksam sind vielmehr das Vertrauen in die Personen, die Workflows erstellen dürfen, und Netzwerkregeln, die begrenzen, welche Ziele das Backend erreichen kann.
- Heym fixiert die aufgelöste Adresse vor dem Verbindungsaufbau, sodass eine DNS-Antwort die Anfrage nach der Prüfung nicht auf eine Metadaten-Adresse verschieben kann. Umgebungs-Proxys sind deaktiviert, solange der Schutz aktiv ist, und Weiterleitungen werden nicht verfolgt.
- Die Seite, die FlareSolverr anschließend für Sie abruft, ist ein separater Hop, den FlareSolverr selbst auflöst. Heym prüft sie nicht; die Einschränkung, wohin der FlareSolverr-Container verbinden darf, gehört daher zu Ihrer Netzwerkrichtlinie.
- Vertrauenswürdige selbstgehostete Bereitstellungen können die Metadaten-Regel mit `HEYM_HTTP_ALLOW_PRIVATE_URLS=true` aufheben. Behalten Sie die Standardeinstellung bei gehosteten oder mandantenfähigen Bereitstellungen bei.

## Verwandte Themen

- [Knotentypen](../reference/node-types.md) – Übersicht aller Knotentypen
- [Playwright-Knoten](./playwright-node.md) – Alternative Browser-Automatisierung
- [Anmeldedaten](../tabs/credentials-tab.md) – FlareSolverr-Anmeldedaten hinzufügen
