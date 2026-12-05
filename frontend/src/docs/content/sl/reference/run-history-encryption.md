# Šifriranje zgodovine izvajanja

Šifriranje zgodovine izvajanja ohranja vhode, izhode in rezultate vozlišč izvajanj workflowa šifrirane v mirovanju. Privzeto jih nihče ne vidi, vključno z lastnikom workflowa in skrbniki instance. Ko nekdo potrebuje izvajanje, ga odklene v [Zgodovini izvajanja](./execution-history.md), strežnik ga za to eno zahtevo dešifrira, odklepanje pa se zapiše v [Revizijo dnevnikov](./audit.md).

## Kdaj ga uporabiti

Uporabite ga za produkcijske workflowe, katerih izvajanja nosijo podatke, ki jih ljudje ne bi smeli brskati: osebne podatke iz obrazcev, klepetov in poštnih predalov, korake HR in obračuna plač, zapise pacientov ali strank, podatke o plačilih. Workflow se še naprej izvaja in ohrani svojo zgodovino; zapečena je le vsebina, odpiranje pa je zabeležena odločitev, ne klik, ki bi ga lahko naredil kdorkoli.

Poročilo [Analiza Workflowa](./workflow-analysis.md) predlaga vklop, ko se zdi, da workflow obdeluje osebne podatke ali je deljen z drugimi ljudmi.

## Vklop

Odprite workflow, prekličite izbiro vseh vozlišč in vklopite **Encrypt run history** v panelu **Properties** na ravni workflowa. Spreminja ga lahko samo lastnik workflowa; sodelavci vidijo njegovo stanje. Vsaka sprememba se zabeleži v revizijo kot `workflow.run_history_encryption` z `enabled=true` ali `enabled=false`.

Nastavitev velja od tega trenutka naprej:

- Izvajanja, zapisana med vklopom, so šifrirana, karkoli jih je zagnalo: webhooki, triggerji, cron, MCP, Portal, table, pripomočki nadzorne plošče in testna izvajanja v urejevalniku na platnu.
- Izvajanja podworkflowa, ki jih zažene šifrirano izvajanje, so prav tako šifrirana.
- Izklop ne dešifrira ničesar. Izvajanja, zabeležena med vklopom, ostanejo šifrirana.

## Kaj se shrani

| Del izvajanja | Shranjeno kot |
|-----------------|-----------|
| Vhodi, izhodi | Šifrirano |
| Izhodi vozlišč, napake, klici orodij, podrobnosti pregleda | Šifrirano |
| Katera vozlišča so se izvedla, njihovo stanje in trajanje | Nešifrirano (plain), da časovnice, analitika in opozorila delujejo naprej |
| Stanje, čas začetka, trajanje, trigger, instanca | Nešifrirano (plain), kot pri vsakem izvajanju |

Medtem ko izvajanje še poteka, vrstica registra, iz katere ga berejo druge instance, drži njegove vhode in rezultate vozlišč zapečene na enak način.

Izvajanje, ki čaka v [čakalni vrsti za sočasnost](./webhooks.md#concurrency-limit-and-queued-runs) ali gre skozi [Porazdelitev obremenitve](./cluster.md), za seboj prav tako pusti vrstico v čakalni vrsti. Njegovi vhodi in del rezultata z izhodi so zapečeni z istim ključem, instanca, ki ga izvede, pa jih dešifrira v pomnilniku.

Nastavitev pokriva zgodovino izvajanja. Klici LLM in Agent se prav tako beležijo kot [Zavihek Zgodovina](../tabs/traces-tab.md), ki se hrani ločeno od zgodovine izvajanja.

Šifriranje je AES-256-GCM. Vsako izvajanje je zapečeno s ključem, ki pripada lastniku workflowa in je izpeljan iz naključne skrivnosti, shranjene za tega uporabnika. Skrivnost je ovita s strežnikovim `ENCRYPTION_KEY`, noben API je nikoli ne vrne, znova pa se šifrira ob [rotaciji ključa](./security.md#rotating-the-key) kot poverilnice. Vsako šifrirano besedilo je vezano na svoje izvajanje, zato ga ni mogoče kopirati na drugo.

## Odklepanje izvajanja

Šifrirana izvajanja prikažejo ikono ključavnice v obeh dialogih zgodovine. Ob izbiri enega se namesto njegovih podatkov prikaže **Encrypted run**.

1. Kliknite **Unlock**.
2. Potrdite v dialogu. Obvesti vas, da bodo vaš račun, workflow, izvajanje in čas zapisani v revizijo dnevnikov.
3. Izvajanje se odpre z vhodi, izhodi in rezultati vozlišč do konca seje.

Dialogi zgodovine nikoli ne prejmejo podatkov šifriranega izvajanja, dokler ni odklenjeno, zato ti vnaprej ne potujejo po omrežju. Odklepanje zahteva vsaj pravico branja workflowa in se zabeleži v revizijo kot `workflow.history_unlock` za lastnike, sodelavce in skrbnike enako, s poljema `permission` in `owned`. Zavrnjeno odklepanje se zabeleži z `outcome=denied`.

Zaklenjenega izvajanja ni mogoče prinesti na platno, ne prek **Prinesi na Platno** ne z dvojnim klikom, dokler ni odklenjeno. Povezava do zaklenjenega izvajanja najprej vpraša **Open this encrypted run?**, potrditev pa je isto zabeleženo odklepanje.

Iskanje po zgodovini poteka na strežniku, ki šifrirano izvajanje ujame samo po njegovem workflowu, stanju in triggerju. Izvajanja, ki ste jih v tej seji odklenili, se ujemajo tudi po svoji vsebini, v vašem brskalniku, v obeh dialogih zgodovine.

## Spremljanje izvajanja v teku

Ko se platno poveže z izvajanjem takšnega workflowa, ki še poteka ali čaka na [človeški pregled](./human-in-the-loop.md), prek **Open live**, povezave na izvajanje ali sledenja nekomu, najprej vpraša **Watch this encrypted run?** (ali **Open this encrypted run?** za ustavljeno). Tudi izvajanje, ki ste ga zagnali v urejevalniku in se ustavi zaradi pregleda, vpraša, preden ga platno nadaljuje s spremljanjem. Nič se ne prenaša, dokler ne potrdite. Potrditev se zabeleži v revizijo kot `workflow.live_run_unlock`, izvajanje pa se nato prenaša z vhodi in rezultati vozlišč, vključno s končnim rezultatom. Oseba, ki je izvajanje zagnala v urejevalniku, ga spremlja neposredno.

[Heym Work](./heym-work.md) prikazuje šifrirana izvajanja na enak način v pogledu Activity in v Quick Drawerju ter jih odklene skozi isti zabeleženi korak.

## Kaj preskoči šifrirana izvajanja

Vse ostalo, kar bere vsebino izvajanja, šifrirana izvajanja izpusti in navede, koliko jih je izpustilo:

| Bralnik | Vedenje |
|--------|----------|
| Chat `get_workflow_run_history` (tudi `heym_chat` prek MCP) | Prikaže izvajanja brez šifriranih, doda `encrypted_runs_skipped`; zavrne podrobnosti šifriranega izvajanja |
| Chat `get_recent_executions` | Izpusti šifrirana izvajanja, doda `encrypted_runs_skipped` |
| [Vozlišče Heym](../nodes/heym-node.md) **Get Execution History** | Izpusti šifrirana izvajanja iz `executions`, doda `encrypted_skipped` |
| URL stanja izvajanja in MCP `heym_execution_status` | Vrne izhode samo klicatelju, ki je izvajanje zagnal, s `status_token` (MCP: `run_token`), ki ga je vrnil odgovor iz čakalne vrste; vsi drugi dobijo stanje z `encrypted: true` in brez izhodov |
| Vzorčni vhodi [Zavihek Evals](../tabs/evals-tab.md) | Uporabi najnovejše izvajanje, ki ni šifrirano |
| Iskanje po zgodovini | Ujame ime workflowa, stanje in trigger šifriranih izvajanj, nikoli njihove vsebine |

Števila in trajanja še vedno vključujejo šifrirana izvajanja, zato se [Zavihek Analitika](../tabs/analytics-tab.md), [Zavihek Opozorila](../tabs/alerts-tab.md) in razčlenitve stanja ne spremenijo. Delo, ki nadaljuje ustavljeno izvajanje, na primer nadaljevanje [Človek-v-zanki](./human-in-the-loop.md) ali veriga [Tabla](../tabs/board-tab.md), dešifrira na strežniku, da se nadaljuje, in nikoli ne prikaže podatkov.

## Sorodno

- [Zgodovina izvajanja](./execution-history.md)
- [Revizija dnevnikov](./audit.md)
- [Varnost](./security.md)
- [Analiza Workflowa](./workflow-analysis.md)
