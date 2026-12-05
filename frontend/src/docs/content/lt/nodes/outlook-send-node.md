# Siuntimas per Outlooką

**Siuntimas per Outlooką** mazgas siunčia el. laišką iš Outlook.com arba Microsoft 365 pašto dėžutės (darbo ar mokyklos) per Microsoft Graph. Jis turi visus [Siųsti el. laišką](./send-email-node.md) mazgo laukus (Gavėjas, Kopija, Akloji kopija, Tema, Turinys ir Drive priedai) ir naudoja tuos pačius `outlook` kredencialus kaip [Outlook Trigger](./outlook-trigger-node.md). Microsoft atsisako SMTP prisijungimo su slaptažodžiu, todėl tai yra būdas siųsti iš Microsoft pašto dėžutės. Išsiųstas el. laiškas rodomas pašto dėžutės aplanke **Išsiųsti elementai**.

## Apžvalga

| Ypatybė | Vertė |
|----------|-------|
| Įvestys | 1 |
| Išvestys | 1 |
| Išvestis | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from` |

## Parametrai

| Parametras | Tipas | Aprašymas |
|-----------|------|-------------|
| `credentialId` | UUID | `outlook` kredencialas (Microsoft OAuth) |
| `fromAddress` | išraiška | Pasirenkama. Kitas siuntimo adresas: paskyros pseudonimas arba bendrinama pašto dėžutė, kurios vardu leidžiama siųsti. Tuščias laukas siunčia kaip prisijungusi paskyra |
| `to` | išraiška | Gavėjas(-ai). Jei keli, atskirkite kableliais; vardas kabutėse, pavyzdžiui, `"Doe, John" <john@example.com>`, laikomas vienu adresu |
| `cc` | išraiška | Kopijos gavėjas(-ai) |
| `bcc` | išraiška | Akloji kopija gavėjas(-ai). Paslėpta nuo kitų gavėjų |
| `subject` | išraiška | El. laiško tema |
| `emailBody` | išraiška | El. laiško turinys. Turinys su HTML žymėmis, pavyzdžiui, `<p>`, `<div>`, `<table>` ar `<br>`, siunčiamas kaip HTML, visa kita kaip tekstas |
| `attachments` | išraiška | Kableliais atskirti [Drive](./drive-node.md) failų ID, kuriuos pridėti. Galima pridėti tik failus, priklausančius workflow savininkui arba bendrinamus su viena iš jo komandų |

Tuščia Tema arba Turinys lieka tuščias. Kiekvienas teksto laukas priima `$` išraiškas, ir kiekvieną jų galima palikti [Agent mazgui](./agent-node.md) užpildyti, kai mazgas prijungtas kaip įrankis.

## Nustatymo vadovas

1. Sukurkite `outlook` kredencialą, kaip aprašyta [Outlook Trigger nustatyme](./outlook-trigger-node.md#setup-guide). Siuntimui reikia Microsoft Graph deleguoto leidimo `Mail.Send` be `Mail.ReadWrite`, `User.Read` ir `offline_access`.
2. Nutempkite **Siuntimas per Outlooką** į drobę ir pasirinkite kredencialą.
3. Palikite **Siuntėjas** tuščią, kad siųstumėte kaip paskyra, arba įveskite kitą adresą. Pačios paskyros adresai rodomi po lauku.
4. Užpildykite **Gavėjas**, **Tema** ir **Turinys**, o pasirinktinai **Kopija**, **Akloji kopija** ir **Priedai**.

### Kredencialai, prijungti prieš Siuntimą per Outlooką

Outlook kredencialams, prijungtiems prieš šio mazgo atsiradimą, buvo suteiktas tik `Mail.ReadWrite`, su kuriuo negalima siųsti. Jų triggeriai vis tiek veikia. Kad su jais siųstumėte, pridėkite `Mail.Send` prie programos API leidimų, tada atidarykite kredencialą skiltyje **Kredencialai** ir dar kartą spustelėkite **Prisijungti**. Iki tol mazgas rodo priminimą po kredencialu, o vykdymas nepavyksta prieš siuntimą.

### Exchange Server (on-premises)

`outlook` kredencialas, prisijungiantis prie organizacijos Exchange Server, siunčia per Exchange Web Services ir išsaugo kopiją aplanke Išsiųsti elementai. `Mail.Send` leidimo ir pakartotinio prisijungimo nereikia; žr. [Exchange Server prisijungimą](../reference/integrations.md#exchange-server-on-premises).

## Siuntėjo adresas

Exchange nusprendžia, kas gali siųsti iš kurio adreso. Siuntimas iš pseudonimo veikia, jei organizacija tai leidžia, o siuntimas iš bendrinamos pašto dėžutės reikalauja leidimo **Siųsti kaip** tai pašto dėžutei. Jei Microsoft atsisako Siuntėjo adreso, mazgas nepavyksta su Microsoft nurodyta priežastimi.

## Pavyzdys

```json
{
  "type": "outlookSend",
  "data": {
    "label": "sendQuote",
    "credentialId": "outlook-credential-uuid",
    "to": "$crmLookup.body.contact_email",
    "cc": "sales@contoso.com",
    "subject": "Your quote $crmLookup.body.quote_number",
    "emailBody": "Hello $crmLookup.body.contact_name,\n\nYour quote is attached.\n\nBest regards",
    "attachments": "$quotePdf.id"
  }
}
```

## Pastabos

- Dideli priedai (3 MB ir didesni) įkeliami dalimis, todėl žinutė gali būti tokio dydžio, kokį leidžia pašto dėžutė (Microsoft 365 numatytasis 35 MB).
- Vykdymas su priedais veikia pagrindinėje klasterio instancijoje, kur yra Drive failai. Be priedų jis gali veikti bet kurioje instancijoje.
- Kitiems el. pašto teikėjams naudokite [Siųsti el. laišką](./send-email-node.md).

## Susiję

- [Outlook Trigger](./outlook-trigger-node.md): paleiskite workflow gavus naują Outlook el. laišką
- [Siuntimas per Gmail](./gmail-send-node.md): tas pats mazgas Gmail
- [Siųsti el. laišką](./send-email-node.md): siųskite per bet kurį SMTP serverį
- [Trečiųjų Šalių Integracijos](../reference/integrations.md#outlook-mail-oauth2): Outlook kredencialo nustatymas
- [Kredencialų Dalijimasis](../reference/credentials-sharing.md#outlook-mailbox-access): ką leidžia Outlook kredencialo bendrinimas
