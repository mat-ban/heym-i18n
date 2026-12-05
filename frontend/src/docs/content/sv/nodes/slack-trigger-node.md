# Slack Trigger

**Slack Trigger**-noden är en ingångspunkt utan indata som tar emot webhooks från Slack Events API och startar en workflow automatiskt. Den hanterar Slacks URL-verifieringsutmaning och verifierar förfrågningars signaturer med en signing secret.

## Översikt

| Egenskap | Värde |
|----------|-------|
| Indata | 0 |
| Utdata | 1 |
| Utdata | `$nodeLabel.event`, `$nodeLabel.headers` |

## Parametrar

| Parameter | Typ | Beskrivning |
|-----------|-----|-------------|
| `credentialId` | UUID | `slack_trigger`-autentiseringsuppgift, eller en `slack_bot`-uppgift med ett signing secret |
| `slackEventScope` | string | Vad som startar en körning: `all` (standard, varje händelse), `messages` (en persons meddelande i en kanal eller DM), `directMessages` (DM till boten), `mentions` (boten nämns), `channel` (meddelanden i en kanal) |
| `slackEventChannel` | string | Kanal-ID för omfånget `channel`, t.ex. `C0123ABCD` |
| `slackEventFilesOnly` | boolean | **Endast meddelanden med filer**: en körning startar bara när meddelandet innehåller filer. Lägg efter triggern till en [Slack](./slack-node.md)-nod med **Download files** för att spara dem i Heym Drive. |

## En Slack-app, många workflows

En Slack-app har en enda Request URL under Event Subscriptions. Använd autentiseringsuppgiftens händelse-URL, `<Heym URL>/api/slack/events/<credential id>`, som visas i nodpanelen och i dialogrutan för Slack Bot-uppgiften. Varje Slack Trigger som använder uppgiften tar emot appens händelser, och var och en startar bara för sitt eget omfång: en workflow kan svara på DM medan en annan bevakar `#support`. Nodens egen webhook-URL fungerar fortfarande när bara den workflowen ska ta emot appen.

## Direktmeddelanden

För att starta på DM behöver appen omfånget `im:history`, bot-händelsen `message.im` och **Messages Tab** påslagen med "Allow users to send Slash commands and messages from the messages tab". Manifestet från en Slack Bot-uppgift ställer in alla tre. Ett DM kommer in med `$nodeLabel.event.channel_type` satt till `im`, och ett svar till `$nodeLabel.event.channel` svarar i samma DM.

## Konfigurationsguide

### 1. Skapa en `slack_trigger`-autentiseringsuppgift

1. Gå till **Settings → Credentials → New Credential**
2. Välj typen **Slack Trigger (Signing Secret)**
3. Klistra in **Signing Secret** från Slack-appen:
   - I Slack: **App settings → Basic Information → App Credentials → Signing Secret**
4. Spara autentiseringsuppgiften

### 2. Lägg till noden i ett workflow

1. Öppna workflowens canvas
2. Dra **Slack Trigger** från nodpanelen till canvas
3. Klicka på noden för att öppna panelen Properties
4. Välj konfigurerad `slack_trigger`-autentiseringsuppgift
5. Kopiera **Webhook URL** som visas i panelen

### 3. Konfigurera Slack-appen

1. Gå till **Event Subscriptions** i Slack-appens inställningar
2. Aktivera **Enable Events**
3. Klistra in Webhook URL i fältet **Request URL**
4. Slack skickar en URL-verifieringsutmaning — Heym svarar automatiskt inom millisekunder
5. Fältet blir grönt: ✓ Verified
6. Prenumerera på de **Bot Events** som behövs (t.ex. `message.channels`, `reaction_added`)
7. Spara ändringarna och installera om appen i arbetsytan om en uppmaning visas

## Utdatafält

Efter att noden har triggats kan efterföljande noder komma åt:

| Uttryck | Beskrivning |
|---------|-------------|
| `$nodeLabel.event` | Fullständigt Slack-eventobjekt |
| `$nodeLabel.event.type` | Eventtyp (t.ex. `"message"`, `"reaction_added"`) |
| `$nodeLabel.event.text` | Meddelandetext (när tillämpligt) |
| `$nodeLabel.event.user` | Slack-användar-ID som triggade eventet |
| `$nodeLabel.event.channel` | Kanal-ID |
| `$nodeLabel.event.ts` | Eventets tidsstämpel |
| `$nodeLabel.event.files` | Filer som delats med meddelandet, när det finns några |
| `$nodeLabel.headers` | Sanerade HTTP-headers från Slack |

## Exempel på workflow

**Slack-meddelande → LLM-svar → Slack skicka:**

```
slackTrigger → llm → slack
```

- **slackTrigger**-etikett: `slackEvent`
- **LLM** användarmeddelande: `"Reply to this Slack message: $slackEvent.event.text"`
- **Slack** meddelande: `$llm.text`

## Säkerhet

- Förfrågningar verifieras med **HMAC-SHA256** med tillhörande signing secret
- Tidsstämplar äldre än **5 minuter** avvisas (skydd mot replay-attacker)
- Känsliga headers (`x-slack-signature`, `authorization` etc.) tas bort innan de når efterföljande noder
- Om ingen autentiseringsuppgift är angiven körs noden utan verifiering — rekommenderas endast för lokal testning

## Anteckningar

- Heym svarar med `200 OK` omedelbart och kör workflowen i bakgrunden — detta uppfyller Slacks krav på svar inom 3 sekunder
- Webhook URL härleds från nodens ID och ändras aldrig, inte ens efter att workflowen byter namn
- Endast en `slackTrigger`-nod per workflow behövs; använd **Switch**- eller **Condition**-noder nedströms för att dirigera olika eventtyper
