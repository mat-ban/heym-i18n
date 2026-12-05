# HTTP

Der **HTTP**-Knoten führt HTTP-Anfragen mit cURL-Syntax aus. Er kann als Startpunkt eines Workflows dienen (keine eingehende Kante) oder Eingaben von vorgelagerten Knoten empfangen.

## Übersicht

| Eigenschaft | Wert |
|----------|-------|
| Eingaben | 0 oder 1 |
| Ausgaben | 1 |
| Ausgabe | `$nodeLabel.status`, `$nodeLabel.body`, `$nodeLabel.headers` |

## Parameter

| Parameter | Typ | Beschreibung |
|-----------|------|-------------|
| `label` | string | Knoten-ID (camelCase) |
| `curl` | string | cURL-Befehl (z. B. `curl -X GET https://api.example.com`) |

## Antwortformat

```json
{
  "status": 200,
  "headers": { "content-type": "application/json", ... },
  "body": "response body or parsed JSON",
  "request": { "method": "POST", "url": "...", "headers": {...} }
}
```

## Zugriff auf die Antwort

- `$httpNode.status` – HTTP-Statuscode
- `$httpNode.body` – Antworttext (String oder geparstes JSON)
- `$httpNode.body.fieldName` – Auf JSON-Felder zugreifen
- `$httpNode.headers` – Antwort-Header

## Beispiel

```json
{
  "type": "http",
  "data": {
    "label": "fetchApi",
    "curl": "curl -X GET https://api.example.com/data"
  }
}
```

Verwende die cURL-Syntax mit `-H` für Header, `-d` für den Body einer POST-Anfrage usw. Wie in curl wird `-XDELETE` als `-X DELETE` gelesen, und kurze Optionen lassen sich kombinieren: `-fsSL` folgt Weiterleitungen und `-sXPOST` entspricht `-s -X POST`. Eine mit `-L` verfolgte Weiterleitung zu einem anderen Schema, Host oder Port überträgt nur die Header `Accept`, `Content-Type` und `User-Agent` des Befehls; Header aus `-H`, `-b`, `-u` oder einem Credential bleiben beim ersten Ursprung. Eine Weiterleitung zum ersten Ursprung behält alle bei, einschließlich eines Upgrades von http auf https auf demselben Host und einer Weiterleitung, die nach dem Besuch eines anderen Ursprungs zurückkehrt, und sie sendet die Cookies, die der Server während der Ausführung gesetzt hat, zusammen mit dem Cookie aus `-b`. `--location-trusted` folgt Weiterleitungen und sendet die Header des Befehls an jeden Host, wie curl es tut; verwende es nur für Hosts, denen du diese Anmeldedaten anvertraust. Eine Weiterleitung mit 307 oder 308 sendet dieselbe Methode und denselben Body an das neue Ziel, auch an einen anderen Ursprung; 301, 302 und 303 ändern einen POST in ein GET ohne Body. Ausdrücke können überall in der curl-Zeichenkette verwendet werden, einschließlich in der URL, einem Header oder einer ganzen Headerzeile. Ein [Header-Credential](../reference/credentials.md) wird zu `key: value` aufgelöst, sodass `-H "$credentials.MyApiKey"` den vollständigen Header sendet:

```
curl -X GET "https://api.example.com/search?q=$query.body.text.urlEncode()" -H "$credentials.MyApiKey"
```

`-u user:password` (wie Stripe, Twilio und Mailgun es für ihre APIs dokumentieren) sendet HTTP Basic Auth; ein expliziter `-H "Authorization: ..."` hat Vorrang, und die Ausgabe zeigt einen Basic-Header als `Basic **`. `--json '{...}'` sendet einen JSON-Body und setzt `Content-Type` und `Accept` auf `application/json`, sofern der Befehl sie nicht setzt. Ein JSON-Body (`application/json` oder ein beliebiger `application/*+json`-Typ) rendert Ausdrücke JSON-sicher, sodass ein Wert mit Anführungszeichen oder Zeilenumbrüchen gültiges JSON bleibt. Bei den `+json`-Typen wird ein Textwert außerhalb von Anführungszeichen, der selbst JSON ist, unverändert eingesetzt, sodass `-d '$json'` weiterhin ein fertiges JSON-Dokument übergeben kann:

```
curl https://api.stripe.com/v1/customers -u "$credentials.Stripe:"
curl https://api.example.com/users --json '{"name": "$input.body.name"}'
```

Wiederholte `-d`-Optionen werden wie bei curl mit `&` verbunden, sodass `-d name=$input.body.name -d email=$input.body.email` beide Felder sendet. `--data-urlencode "name=value"` kodiert den Teil nach dem ersten `=` prozentual, sobald seine Ausdrücke gefüllt sind, sodass ein `+`, `&` oder `#` in einem Wert in diesem Wert bleibt. `-G` sendet die Daten als Query-String der URL eines GET statt als Body, so wie Stripe seine Listen-Endpoints dokumentiert; ein explizites `-X` setzt weiterhin die Methode. `-A`, `-b 'name=value'` und `-e` setzen `User-Agent`, `Cookie` und `Referer`, und derselbe mit `-H` angegebene Header hat Vorrang:

```
curl -G https://api.stripe.com/v1/customers -u "$credentials.Stripe:" -d limit=3
curl -G "https://quickbooks.api.intuit.com/v3/company/$input.body.realm/query" --data-urlencode "query=SELECT * FROM Customer WHERE PrimaryEmailAddr = '$input.body.email'"
```

`-I` (`--head`) sendet eine `HEAD`-Anfrage, sofern `-X` nicht die Methode setzt; wie curl lehnt es `-d`, `--data` oder `--json` ab (mit `-G` gehen die Daten in den Query-String). `-x` (`--proxy`, `--proxy1.0`) wird nicht verwendet: Der Knoten verbindet sich direkt mit der URL.

Anführungszeichen und Leerzeichen innerhalb eines Ausdrucks gehören zum Ausdruck und nicht zum cURL-Befehl, sodass Methoden mit String-Argumenten inline funktionieren:

```
curl "https://r.jina.ai/$url.text.replaceAll("\n", "").strip()" -H "Authorization: $credentials.Jina"
```

## Authentifizierung mit Anmeldedaten

`$credentials.Name` wird für jeden [Credential](../reference/credentials.md)-Typ zu einem anderen Wert aufgelöst, sodass die Header-Zeile vom Typ abhängt:

| Credential-Typ | `$credentials.Name` wird aufgelöst zu | Header |
|-----------------|---------------------------------|--------|
| Bearer | `Bearer <token>` | `-H "Authorization: $credentials.Name"` |
| Header | `<Header-Name>: <value>` | `-H "$credentials.Name"` |
| OpenAI, Custom, Cohere | Der rohe API-Schlüssel | `-H "Authorization: Bearer $credentials.Name"` |
| Google | Der rohe API-Schlüssel | `-H "x-goog-api-key: $credentials.Name"` |
| ElevenLabs | Der rohe API-Schlüssel | `-H "xi-api-key: $credentials.Name"` |
| Google Sheets, Google Drive | Ein frisches OAuth-Zugriffstoken, das bei Ablauf erneuert wird | `-H "Authorization: Bearer $credentials.Name"` |
| GitHub, Notion, Sentry | Das Token | `-H "Authorization: Bearer $credentials.Name"` |

Ein Bearer-Credential enthält bereits das Präfix `Bearer `, sodass ein weiteres `Bearer Bearer …` sendet. Google Sheets- und Google Drive-Credentials ermöglichen Aufrufe von Google-APIs, die ihr Knoten nicht abdeckt, etwa das Hinzufügen eines Tabs zu einer Tabelle, innerhalb der Scopes, die dem Credential gewährt wurden. Wenn ein Name kein einfacher Bezeichner ist (er enthält `-`, beginnt mit einer Ziffer oder ist ein reserviertes Wort), verwende die Klammerform: `-H "Authorization: $credentials["my-api-key"]"`.

Wenn der [AI Assistant](../reference/ai-assistant.md) oder der [Chat](../tabs/chat-tab.md) eine HTTP-Anfrage erstellt, die Authentifizierung benötigt, und kein dedizierter Knoten den Dienst abdeckt, fragt er, welche Anmeldedaten verwendet werden sollen. Wähle eine aus, ändere den vorausgefüllten Header-Namen, wenn die API einen anderen erwartet, und er schreibt die Header-Zeile für dich. Der Assistent sieht Namen und Typen von Anmeldedaten, niemals deren Werte. Wenn du keine passenden Anmeldedaten hast, bietet die Frage an, welche zu erstellen. Secrets, die in die Ausgabe des Knotens gelangen, etwa die gesendeten `request.headers`, werden in Ausführungsergebnissen maskiert.

## Sicherheit ausgehender Verbindungen

- Standardmäßig muss die URL `http://` oder `https://` verwenden und nur in öffentliche Adressen auflösen. Loopback-, private, Link-Local-, Multicast- und Cloud-Metadata-Ziele sind blockiert.
- Heym validiert die aufgelösten Adressen und fixiert das Verbindungsziel, um DNS-Rebinding zu verhindern. Umgebungs-Proxys sind deaktiviert, solange der Schutz aktiv ist. Weiterleitungen werden standardmäßig nicht verfolgt; füge die cURL-Option `-L` hinzu, um ihnen zu folgen. Wenn aktiviert, wird jeder Weiterleitungsschritt gegen dieselbe Richtlinie für öffentliche Adressen geprüft und vor dem Verbinden fixiert.
- Vertrauenswürdige selbst gehostete Deployments, die absichtlich Verbindungen zu internen Diensten herstellen, können `HEYM_HTTP_ALLOW_PRIVATE_URLS=true` setzen. Belasse den Standard in gehosteten oder Multi-Tenant-Deployments.

**Upgrade-Hinweis für v0.0.105:** Diese instanzweite Richtlinie schützt jetzt auch Ziele, die aus Anmeldedaten stammen und von Jira, Sentry, GitHub, Grist, Supabase, ClickHouse, benutzerdefinierter LLM-Ausführung und Modellerkennung, dem AI Assistant, Guardrails und RAG-Embeddings verwendet werden. Bestehende Anmeldedaten, die auf Loopback-, private oder Link-Local-Adressen zeigen, werden abgelehnt, es sei denn, `HEYM_HTTP_ALLOW_PRIVATE_URLS=true` ist auf einer vertrauenswürdigen selbst gehosteten Instanz aktiviert. Solange der Schutz aktiv ist, ignorieren geschützte HTTP-Clients `HTTP_PROXY` und `HTTPS_PROXY`; das Aktivieren der Opt-out stellt sie wieder her. Betreiber-CA-Bundles, die über `SSL_CERT_FILE` oder `SSL_CERT_DIR` konfiguriert sind, bleiben unterstützt. ClickHouse wird vor dem Öffnen der Verbindung geprüft, aber nicht zum Zeitpunkt des Verbindungsaufbaus fixiert, da clickhouse-connect seinen eigenen urllib3-Transport mitbringt.

## Verwandtes

- [Knotentypen](../reference/node-types.md) – Übersicht aller Knotentypen
- [Trigger](../reference/triggers.md) – HTTP als Einstiegspunkt in Workflows
- [Reiter Anmeldedaten](../tabs/credentials-tab.md) – API-Keys für authentifizierte Anfragen hinzufügen
