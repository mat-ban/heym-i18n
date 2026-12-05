# Enkripcija povijesti izvršavanja

Enkripcija povijesti izvršavanja čuva ulaze, izlaze i rezultate čvorova izvršavanja nekog workflowa kriptirane u mirovanju. Nitko ih prema zadanim postavkama ne vidi, uključujući vlasnika workflowa i administratore instance. Kada nekome treba izvršavanje, otključava ga u [Povijesti Izvršavanja](./execution-history.md), poslužitelj ga dekriptira za taj jedan zahtjev, a otključavanje se zapisuje u [Evidenciju Revizije](./audit.md).

## Kada ga koristiti

Koristite ga za produkcijske workflowe čija izvršavanja nose podatke koje ljudi ne bi trebali pregledavati: osobne podatke iz obrazaca, razgovora i poštanskih sandučića, korake HR-a i obračuna plaća, zapise pacijenata ili kupaca, podatke o plaćanju. Workflow se nastavlja izvršavati i zadržava svoju povijest; samo je sadržaj zapečaćen, a njegovo otvaranje je zabilježena odluka umjesto klika koji bilo tko može napraviti.

Izvještaj [Analiza Workflows-a](./workflow-analysis.md) predlaže njegovo uključivanje kada se čini da workflow obrađuje osobne podatke ili je podijeljen s drugim ljudima.

## Uključivanje

Otvorite workflow, poništite odabir svih čvorova i uključite **Encrypt run history** u panelu **Properties** na razini workflowa. Samo ga vlasnik workflowa može promijeniti; suradnici vide njegovo stanje. Svaka promjena evidentira se u reviziji kao `workflow.run_history_encryption` s `enabled=true` ili `enabled=false`.

Postavka se primjenjuje od tog trenutka:

- Izvršavanja zapisana dok je uključena kriptirana su, bez obzira što ih je pokrenulo: webhookovi, triggeri, cron, MCP, Portal, boardovi, widgeti nadzorne ploče i testna izvršavanja editora na platnu.
- Izvršavanja podworkflowa koja pokrene kriptirano izvršavanje također su kriptirana.
- Isključivanje ne dekriptira ništa. Izvršavanja zabilježena dok je bila uključena ostaju kriptirana.

## Što se pohranjuje

| Dio izvršavanja | Pohranjuje se kao |
|-----------------|-----------|
| Ulazi, izlazi | Kriptirano |
| Izlazi čvorova, greške, pozivi alata, detalji pregleda | Kriptirano |
| Koji su čvorovi izvršeni, njihov status i trajanje | Otvoreno (plain), kako bi vremenske trake, analitika i upozorenja nastavili raditi |
| Status, vrijeme početka, trajanje, trigger, instanca | Otvoreno (plain), kao i za svako izvršavanje |

Dok se izvršavanje još odvija, registry red iz kojeg ga čitaju druge instance drži njegove ulaze i rezultate čvorova zapečaćene na isti način.

Izvršavanje koje čeka u [redu za istovremenost](./webhooks.md#concurrency-limit-and-queued-runs) ili prolazi kroz [Distribuciju Opterećenja](./cluster.md) također ostavlja za sobom red u redu čekanja. Njegovi ulazi i dio rezultata s izlazima zapečaćeni su istim ključem, a instanca koja ga izvršava dekriptira ih u memoriji.

Postavka obuhvaća povijest izvršavanja. LLM i Agent pozivi također se bilježe kao [Tablica Izvršavanja](../tabs/traces-tab.md), koja se čuva odvojeno od povijesti izvršavanja.

Enkripcija je AES-256-GCM. Svako izvršavanje zapečaćeno je ključem koji pripada vlasniku workflowa i izveden je iz slučajne tajne koja se čuva za tog korisnika. Tajna je omotana poslužiteljevim `ENCRYPTION_KEY`, nikada je ne vraća nijedan API, a ponovno se kriptira [rotacijom ključa](./security.md#rotating-the-key) poput vjerodajnica. Svaki je šifrirani tekst vezan uz vlastito izvršavanje, pa se ne može kopirati na drugo.

## Otključavanje izvršavanja

Kriptirana izvršavanja prikazuju ikonu lokota u oba dijaloga povijesti. Odabirom jednog prikazuje se **Encrypted run** umjesto njegovih podataka.

1. Kliknite **Unlock**.
2. Potvrdite u dijalogu. Obavještava vas da će vaš račun, workflow, izvršavanje i vrijeme biti zapisani u evidenciju revizije.
3. Izvršavanje se otvara s ulazima, izlazima i rezultatima čvorova do kraja sesije.

Dijalozi povijesti nikada ne primaju podatke kriptiranog izvršavanja dok se ne otključa, pa oni unaprijed ne putuju mrežom. Otključavanje zahtijeva barem pristup čitanju workflowa i evidentira se u reviziji kao `workflow.history_unlock` za vlasnike, suradnike i administratore jednako, s poljima `permission` i `owned`. Odbijeno otključavanje evidentira se s `outcome=denied`.

Zaključano izvršavanje ne može se dovesti na platno, ni putem **Donesi na Platno** ni dvoklikom, dok se ne otključa. Poveznica na izvršavanje prema zaključanom izvršavanju najprije pita **Open this encrypted run?**, a potvrda je isto evidentirano otključavanje.

Pretraga povijesti izvodi se na poslužitelju, koji kriptirano izvršavanje podudara samo prema njegovu workflowu, statusu i triggeru. Izvršavanja koja ste otključali u ovoj sesiji također se podudaraju prema svom sadržaju, u vašem pregledniku, u oba dijaloga povijesti.

## Praćenje izvršavanja koje je u tijeku

Kada se platno poveže s izvršavanjem takvog workflowa koje još traje ili čeka [pregled](./human-in-the-loop.md), putem **Open live**, poveznice na izvršavanje ili nečijeg praćenja, najprije pita **Watch this encrypted run?** (ili **Open this encrypted run?** za pauzirano). Izvršavanje koje ste pokrenuli u editoru i koje se pauzira radi pregleda također pita prije nego što ga platno nastavi pratiti. Ništa se ne prenosi dok ne potvrdite. Potvrda se evidentira u reviziji kao `workflow.live_run_unlock`, a izvršavanje se zatim prenosi sa svojim ulazima i rezultatima čvorova, uključujući konačni rezultat. Osoba koja je pokrenula izvršavanje u editoru prati ga izravno.

[Heym Work](./heym-work.md) prikazuje kriptirana izvršavanja na isti način u Activity i Quick Draweru te ih otključava kroz isti evidentirani korak.

## Što preskače kriptirana izvršavanja

Sve ostalo što čita sadržaj izvršavanja izostavlja kriptirana izvršavanja i navodi koliko ih je izostavilo:

| Čitač | Ponašanje |
|--------|----------|
| Chat `get_workflow_run_history` (također `heym_chat` putem MCP-a) | Prikazuje izvršavanja bez kriptiranih, dodaje `encrypted_runs_skipped`; odbija detalje kriptiranog izvršavanja |
| Chat `get_recent_executions` | Izostavlja kriptirana izvršavanja, dodaje `encrypted_runs_skipped` |
| [Heym](../nodes/heym-node.md) čvor **Get Execution History** | Izostavlja kriptirana izvršavanja iz `executions`, dodaje `encrypted_skipped` |
| URL statusa izvršavanja i MCP `heym_execution_status` | Vraćaju izlaze samo pozivatelju koji je pokrenuo izvršavanje, s `status_token` (MCP: `run_token`) koji je vratio odgovor iz reda čekanja; svi ostali dobivaju status s `encrypted: true` i bez izlaza |
| Uzorci ulaza [Evals Tab](../tabs/evals-tab.md) | Koristi posljednje izvršavanje koje nije kriptirano |
| Pretraga povijesti | Podudara naziv workflowa, status i trigger kriptiranih izvršavanja, nikada njihov sadržaj |

Brojke i trajanja i dalje uključuju kriptirana izvršavanja, pa se [Analytics Tab](../tabs/analytics-tab.md), [Kartica Upozorenja](../tabs/alerts-tab.md) i raščlambe statusa ne mijenjaju. Rad koji nastavlja pauzirano izvršavanje, kao što je nastavak [Čovjek-u-povezivanju](./human-in-the-loop.md) ili lanac [Odbor](../tabs/board-tab.md), dekriptira na poslužitelju kako bi se nastavio i nikada ne prikazuje podatke.

## Povezano

- [Povijest Izvršavanja](./execution-history.md)
- [Evidencija Revizije](./audit.md)
- [Sigurnost](./security.md)
- [Analiza Workflows-a](./workflow-analysis.md)
