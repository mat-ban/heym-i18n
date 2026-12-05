# Siuntimas per Gmail

**Siuntimas per Gmail** mazgas siunčia el. laišką iš Gmail arba Google Workspace paskyros per Gmail API, naudodamas tuos pačius `gmail` kredencialus kaip [Gmail Trigger](./gmail-trigger-node.md). Jis turi visus [Siųsti el. laišką](./send-email-node.md) mazgo laukus (Gavėjas, Kopija, Akloji kopija, Tema, Turinys ir Drive priedai), ir nereikia nustatyti App Password ar SMTP serverio. Išsiųstas el. laiškas rodomas paskyros aplanke **Išsiųsti elementai**.

## Apžvalga

| Ypatybė | Vertė |
|----------|-------|
| Įvestys | 1 |
| Išvestys | 1 |
| Išvestis | `$nodeLabel.status`, `$nodeLabel.to`, `$nodeLabel.cc`, `$nodeLabel.bcc`, `$nodeLabel.subject`, `$nodeLabel.attachment_count`, `$nodeLabel.from`, `$nodeLabel.message_id`, `$nodeLabel.thread_id` |

## Parametrai

| Parametras | Tipas | Aprašymas |
|-----------|------|-------------|
| `credentialId` | UUID | `gmail` kredencialas (Google OAuth) |
| `fromAddress` | išraiška | Pasirenkama. Vienas iš paskyros adresų, nurodytų **Siųsti laiškus kaip**. Tuščias laukas siunčia kaip paskyra su Gmail nurodytu vardu |
| `to` | išraiška | Gavėjas(-ai). Jei keli, atskirkite kableliais; vardas kabutėse, pavyzdžiui, `"Doe, John" <john@example.com>`, laikomas vienu adresu |
| `cc` | išraiška | Kopijos gavėjas(-ai) |
| `bcc` | išraiška | Akloji kopija gavėjas(-ai). Paslėpta nuo kitų gavėjų |
| `subject` | išraiška | El. laiško tema |
| `emailBody` | išraiška | El. laiško turinys. Turinys su HTML žymėmis, pavyzdžiui, `<p>`, `<div>`, `<table>` ar `<br>`, siunčiamas kaip HTML su paprasto teksto alternatyva |
| `attachments` | išraiška | Kableliais atskirti [Drive](./drive-node.md) failų ID, kuriuos pridėti. Galima pridėti tik failus, priklausančius workflow savininkui arba bendrinamus su viena iš jo komandų |

Tuščia Tema arba Turinys lieka tuščias. Kiekvienas teksto laukas priima `$` išraiškas, ir kiekvieną jų galima palikti [Agent mazgui](./agent-node.md) užpildyti, kai mazgas prijungtas kaip įrankis.

## Nustatymo vadovas

1. Sukurkite `gmail` kredencialą, kaip aprašyta [Gmail Trigger nustatyme](./gmail-trigger-node.md#setup-guide). Tas pats kredencialas nuskaito ir siunčia el. laiškus: `gmail.modify` apima abu, todėl kredencialas, kuris jau paleidžia Gmail Trigger, gali siųsti be pakartotinio prisijungimo.
2. Nutempkite **Siuntimas per Gmail** į drobę ir pasirinkite kredencialą.
3. Palikite **Siuntėjas** tuščią, kad siųstumėte kaip paskyra, arba spustelėkite vieną iš paskyros adresų, rodomų po lauku. Sąraše pateikiamas pagrindinis adresas ir **Siųsti laiškus kaip** pseudonimai, nustatyti Gmail nustatymuose.
4. Užpildykite **Gavėjas**, **Tema** ir **Turinys**, o pasirinktinai **Kopija**, **Akloji kopija** ir **Priedai**.

## Siuntėjo adresas

Gmail siunčia tik iš adreso, kurį turi paskyra: savo pagrindinio adreso arba patvirtinto **Siųsti laiškus kaip** pseudonimo. Jei **Siuntėjas** nurodo bet kurį kitą adresą, mazgas nepavyksta su aiškia klaida prieš siuntimą, o ne Gmail tyliai siunčia iš pagrindinio adreso.

## Pavyzdys

Atsakykite į el. laišką, kuriuo Gmail Trigger su žymeniu `supportGmail` pradėjo vykdymą:

```json
{
  "type": "gmailSend",
  "data": {
    "label": "replyByGmail",
    "credentialId": "gmail-credential-uuid",
    "fromAddress": "support@example.com",
    "to": "$supportGmail.email.fromAddresses[0].email",
    "subject": "Re: $supportGmail.email.subject",
    "emailBody": "<p>Hi,</p><p>$draftReply.text</p>",
    "attachments": "$drive.id"
  }
}
```

## Pastabos

- Gmail priima žinutes iki 35 MB, įskaitant priedus.
- `message_id` ir `thread_id` yra išsiųsto el. laiško Gmail ID vėlesniam mazgui, kuris jam prideda etiketę arba jį suranda.
- Vykdymas su priedais veikia pagrindinėje klasterio instancijoje, kur yra Drive failai. Be priedų jis gali veikti bet kurioje instancijoje.
- Kitiems el. pašto teikėjams naudokite [Siųsti el. laišką](./send-email-node.md).

## Susiję

- [Gmail Trigger](./gmail-trigger-node.md): paleiskite workflow gavus naują Gmail el. laišką
- [Siuntimas per Outlooką](./outlook-send-node.md): tas pats mazgas Outlook ir Microsoft 365
- [Siųsti el. laišką](./send-email-node.md): siųskite per bet kurį SMTP serverį
- [Trečiųjų Šalių Integracijos](../reference/integrations.md#gmail-oauth2): Gmail kredencialo nustatymas
- [Kredencialų Dalijimasis](../reference/credentials-sharing.md#gmail-mailbox-access): ką leidžia Gmail kredencialo bendrinimas
