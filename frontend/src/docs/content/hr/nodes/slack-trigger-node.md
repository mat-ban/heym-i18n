# Slack Trigger

Čvor **Slack Trigger** je ulazna točka bez ulaza koja prima Slack Events API webhookove i automatski pokreće workflow. Upravlja Slackovim izazovom za verifikaciju URL-a i provjerava potpise zahtjeva pomoću signing secreta.

## Pregled

| Svojstvo | Vrijednost |
|----------|-------|
| Ulazi | 0 |
| Izlazi | 1 |
| Izlaz | `$nodeLabel.event`, `$nodeLabel.headers` |

## Parametri

| Parametar | Tip | Opis |
|-----------|------|-------------|
| `credentialId` | UUID | Vjerodajnica `slack_trigger` ili vjerodajnica `slack_bot` sa signing secretom |
| `slackEventScope` | string | Što pokreće izvršavanje: `all` (zadano, svaki događaj), `messages` (poruka osobe u kanalu ili DM-u), `directMessages` (DM-ovi botu), `mentions` (bot je spomenut), `channel` (poruke u jednom kanalu) |
| `slackEventChannel` | string | ID kanala za opseg `channel`, npr. `C0123ABCD` |
| `slackEventFilesOnly` | boolean | **Samo poruke s datotekama**: izvršavanje započinje samo kad poruka sadrži datoteke. Dodajte nakon triggera čvor [Slack](./slack-node.md) s **Download files** da ih spremite u Heym Drive. |

## Jedna Slack aplikacija, više workflowa

Slack aplikacija ima jedan Request URL u Event Subscriptions. Upotrijebite URL događaja vjerodajnice, `<Heym URL>/api/slack/events/<credential id>`, prikazan u panelu čvora i u dijalogu vjerodajnice Slack Bot. Svaki Slack Trigger koji koristi vjerodajnicu prima događaje aplikacije i svaki započinje samo za vlastiti opseg: jedan workflow može odgovarati na DM-ove dok drugi nadzire `#support`. Vlastiti webhook URL čvora i dalje radi kad samo taj jedan workflow treba primati aplikaciju.

## Izravne poruke

Za pokretanje na DM-ovima aplikacija treba opseg `im:history`, bot događaj `message.im` i uključen **Messages Tab** s "Allow users to send Slash commands and messages from the messages tab". Manifest iz vjerodajnice Slack Bot postavlja sva tri. DM dolazi s `$nodeLabel.event.channel_type` postavljenim na `im`, a odgovor na `$nodeLabel.event.channel` odgovara u istom DM-u.

## Vodič za postavljanje

### 1. Izradite `slack_trigger` vjerodajnicu

1. Idite na **Settings → Credentials → New Credential**
2. Odaberite tip **Slack Trigger (Signing Secret)**
3. Zalijepite **Signing Secret** iz svoje Slack aplikacije:
   - U Slacku: **App settings → Basic Information → App Credentials → Signing Secret**
4. Spremite vjerodajnicu

### 2. Dodajte čvor u svoj workflow

1. Otvorite canvas workflowa
2. Povucite **Slack Trigger** iz panela čvorova na canvas
3. Kliknite na čvor da otvorite panel Properties
4. Odaberite svoju `slack_trigger` vjerodajnicu
5. Kopirajte **Webhook URL** prikazan u panelu

### 3. Konfigurirajte svoju Slack aplikaciju

1. U postavkama svoje Slack aplikacije idite na **Event Subscriptions**
2. Uključite **Enable Events**
3. Zalijepite Webhook URL u polje **Request URL**
4. Slack šalje izazov za verifikaciju URL-a — Heym automatski odgovara u roku od nekoliko milisekundi
5. Polje postaje zeleno: ✓ Verified
6. Pretplatite se na **Bot Events** koje trebate (npr. `message.channels`, `reaction_added`)
7. Spremite promjene i ponovno instalirajte aplikaciju u svoj workspace ako se to zatraži

## Izlazna polja

Nakon što se čvor pokrene, nizvodni čvorovi mogu pristupiti:

| Izraz | Opis |
|------------|-------------|
| `$nodeLabel.event` | Potpuni Slack event objekt |
| `$nodeLabel.event.type` | Tip događaja (npr. `"message"`, `"reaction_added"`) |
| `$nodeLabel.event.text` | Tekst poruke (kada je primjenjivo) |
| `$nodeLabel.event.user` | Slack user ID osobe koja je pokrenula događaj |
| `$nodeLabel.event.channel` | ID kanala |
| `$nodeLabel.event.ts` | Vremenska oznaka događaja |
| `$nodeLabel.event.files` | Datoteke podijeljene s porukom, ako ih ima |
| `$nodeLabel.headers` | Sanitizirani HTTP headers iz Slacka |

## Primjer workflowa

**Slack poruka → LLM odgovor → Slack slanje:**

```
slackTrigger → llm → slack
```

- **slackTrigger** oznaka: `slackEvent`
- **LLM** korisnička poruka: `"Reply to this Slack message: $slackEvent.event.text"`
- **Slack** poruka: `$llm.text`

## Sigurnost

- Zahtjevi se provjeravaju pomoću **HMAC-SHA256** s vašim signing secretom
- Vremenske oznake starije od **5 minuta** se odbijaju (prevencija replay napada)
- Osjetljivi headers (`x-slack-signature`, `authorization` itd.) uklanjaju se prije nego stignu do nizvodnih čvorova
- Ako vjerodajnica nije postavljena, čvor radi bez verifikacije — preporučuje se samo za lokalno testiranje

## Napomene

- Heym odmah odgovara s `200 OK` i pokreće workflow u pozadini — to zadovoljava Slackov zahtjev za odgovorom unutar 3 sekunde
- Webhook URL izvodi se iz ID-a čvora i nikada se ne mijenja, čak i nakon preimenovanja workflowa
- Potreban je samo jedan `slackTrigger` čvor po workflowu; koristite **Switch** ili **Condition** čvorove nizvodno za usmjeravanje različitih tipova događaja
