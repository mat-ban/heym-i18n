# Käivituste ajaloo krüpteerimine

Käivituste ajaloo krüpteerimine hoiab workflow' käivituste sisendid, väljundid ja sõlmede tulemused puhkeolekus krüpteerituna. Vaikimisi ei näe neid keegi, sealhulgas workflow omanik ja instantsi administraatorid. Kui keegi käivitust vajab, avab ta selle [Käivituste ajaloos](./execution-history.md), server dekrüpteerib selle selle ühe päringu jaoks ja avamine kirjutatakse [auditi logisse](./audit.md).

## Millal seda kasutada

Kasutage seda tootmisworkflow'de jaoks, mille käivitused kannavad andmeid, mida inimesed ei peaks sirvima: isikuandmed vormidest, vestlustest ja postkastidest, personali- ja palgaarvestuse sammud, patsiendi- või kliendiandmed, makseandmed. Workflow jätkab töötamist ja säilitab oma ajaloo; ainult sisu on pitseeritud ning selle avamine on logitud otsus, mitte klõps, mida igaüks saab teha.

[Workflow analüüsi](./workflow-analysis.md) raport soovitab selle sisse lülitada, kui workflow näib töötlevat isikuandmeid või on teistega jagatud.

## Selle sisselülitamine

Avage workflow, tühistage kõigi sõlmede valik ja lülitage workflow tasandi **Atribuudid** paneelil sisse **Krüpteeri käivituste ajalugu**. Seda saab muuta ainult workflow omanik; kaastöötajad näevad selle olekut. Iga muudatus logitakse auditi logisse kui `workflow.run_history_encryption` väärtusega `enabled=true` või `enabled=false`.

Seade kehtib sellest hetkest alates:

- Sisselülitatuna kirjutatud käivitused krüpteeritakse, olenemata sellest, mis need algatas: webhookid, triggerid, cron, MCP, portaal, tahvlid, dashboard'i vidinad ja lõuendil tehtud editori testkäivitused.
- Alamworkflow'de käivitused, mille algatas krüpteeritud käivitus, krüpteeritakse samuti.
- Väljalülitamine ei dekrüpteeri midagi. Sisselülitatuna salvestatud käivitused jäävad krüpteerituks.

## Mida salvestatakse

| Käivituse osa | Salvestatakse |
|-----------------|-----------|
| Sisendid, väljundid | Krüpteerituna |
| Sõlmede väljundid, vead, tööriistakutsed, ülevaatamise üksikasjad | Krüpteerituna |
| Millised sõlmed töötasid, nende olek ja kestus | Krüpteerimata, et ajajooned, analüütika ja teavitused töötaksid edasi |
| Olek, algusaeg, kestus, trigger, instants | Krüpteerimata, nagu iga käivituse puhul |

Kui käivitus on veel pooleli, hoiab registri rida, millest teised instantsid seda loevad, selle sisendid ja sõlmede tulemused samamoodi pitseerituna.

Ka [samaaegsuse järjekorras](./webhooks.md#concurrency-limit-and-queued-runs) ootav või [koormuse jaotamise](./cluster.md) kaudu kulgev käivitus jätab endast järjekorra rea. Selle sisendid ja tulemuse väljundite osa pitseeritakse sama võtmega ning seda käitav instants dekrüpteerib need mälus.

Seade katab käivituste ajaloo. LLM- ja Agent-kutsed salvestatakse ka [Jälgedena](../tabs/traces-tab.md), mida hoitakse käivituste ajaloost eraldi.

Krüpteerimine on AES-256-GCM. Iga käivitus pitseeritakse võtmega, mis kuulub workflow omanikule ja tuletatakse selle kasutaja jaoks hoitavast juhuslikust saladusest. Saladus mähitakse serveri `ENCRYPTION_KEY`-ga, seda ei tagastata kunagi ühegi API poolt ja see krüpteeritakse uuesti [võtme rotatsiooniga](./security.md#rotating-the-key) nagu mandaadid. Iga šifritekst on seotud oma käivitusega, seega ei saa seda teisele kopeerida.

## Käivituse avamine

Krüpteeritud käivitused näitavad mõlemas ajaloodialoogis lukust ikooni. Ühe valimisel kuvatakse selle andmete asemel **Krüpteeritud käivitus**.

1. Klõpsake **Ava**.
2. Kinnitage dialoogis. See teatab, et teie konto, workflow, käivitus ja aeg kirjutatakse auditi logisse.
3. Käivitus avaneb oma sisendite, väljundite ja sõlmede tulemustega ülejäänud sessiooni ajaks.

Ajaloodialoogid ei saa kunagi krüpteeritud käivituse andmeid enne selle avamist, seega ei liigu need eelnevalt võrgu kaudu. Avamine nõuab vähemalt workflow' lugemisõigust ja logitakse auditi logisse kui `workflow.history_unlock` võrdselt omanikele, kaastöötajatele ja administraatoritele, väljadega `permission` ja `owned`. Keeldutud avamine logitakse väljaga `outcome=denied`.

Lukustatud käivitust ei saa lõuendile tuua ei **Bring to Canvas** ega topeltklõpsamisega enne selle avamist. Lukustatud käivitusele viiv käivituse link küsib esmalt **Kas avada see krüpteeritud käivitus?** ja kinnitamine on sama logitud avamine.

Ajaloo otsing töötab serveris, mis sobitab krüpteeritud käivitust ainult selle workflow', oleku ja triggeri järgi. Selles sessioonis avatud käivitusi sobitatakse lisaks nende sisu järgi teie brauseris, mõlemas ajaloodialoogis.

## Toimiva käivituse jälgimine

Kui lõuend ühendub sellise workflow' käivitusega, mis on veel pooleli või ootab [ülevaatamist](./human-in-the-loop.md), **Ava reaalajas** kaudu, käivituse lingi kaudu või kellegi jälgimisega, küsib see esmalt **Kas jälgida seda krüpteeritud käivitust?** (või peatatud käivituse puhul **Kas avada see krüpteeritud käivitus?**). Ka editoris alustatud käivitus, mis peatub ülevaatamiseks, küsib enne, kui lõuend jätkab selle jälgimist. Midagi ei striimita enne kinnitamist. Kinnitus logitakse auditi logisse kui `workflow.live_run_unlock` ja seejärel striimitakse käivitust selle sisendite ja sõlmede tulemustega, sealhulgas lõpptulemusega. Inimene, kes käivituse editoris alustas, jälgib seda otse.

[Heym Work](./heym-work.md) näitab krüpteeritud käivitusi samamoodi jaotises Aktiivsus ja Kiirsahtlis ning avab need sama logitud sammu kaudu.

## Mis jätavad krüpteeritud käivitused vahele

Kõik muu käivituste sisu lugev jätab krüpteeritud käivitused välja ja ütleb, kui mitu jäeti välja:

| Lugeja | Käitumine |
|--------|----------|
| Vestlus `get_workflow_run_history` (ka `heym_chat` MCP kaudu) | Loetleb käivitused ilma krüpteerituteta, lisab `encrypted_runs_skipped`; keeldub krüpteeritud käivituse üksikasjadest |
| Vestlus `get_recent_executions` | Jätab krüpteeritud käivitused välja, lisab `encrypted_runs_skipped` |
| [Heymi sõlm](../nodes/heym-node.md) **Get Execution History** | Jätab krüpteeritud käivitused välja `executions`-est, lisab `encrypted_skipped` |
| Käivituse oleku URL ja MCP `heym_execution_status` | Tagastab väljundid ainult käivituse alustanud kutsujale `status_token`-iga (MCP: `run_token`), mille selle järjekorras olnud vastus tagastas; kõik teised saavad oleku väärtusega `encrypted: true` ja ilma väljunditeta |
| [Hindamiste](../tabs/evals-tab.md) näidissisendid | Kasutab uusimat käivitust, mis ei ole krüpteeritud |
| Ajaloo otsing | Sobitab krüpteeritud käivituste workflow' nime, olekut ja triggerit, mitte kunagi nende sisu |

Arvud ja kestused sisaldavad endiselt krüpteeritud käivitusi, seega [Analüütika](../tabs/analytics-tab.md), [Teavitused](../tabs/alerts-tab.md) ja oleku jaotused jäävad muutumatuks. Peatatud käivitust jätkav töö, näiteks [Human-in-the-Loop](./human-in-the-loop.md) jätkamine või [Tahvli](../tabs/board-tab.md) ahel, dekrüpteerib serveris jätkamiseks ega näita kunagi andmeid.

## Seotud

- [Käivituste ajalugu](./execution-history.md)
- [Auditi logimine](./audit.md)
- [Turvalisus](./security.md)
- [Workflow analüüs](./workflow-analysis.md)
