# Xifratge de l'historial d'execucions

El xifratge de l'historial d'execucions manté xifrades en repòs les entrades, les sortides i els resultats dels nodes de les execucions d'un workflow. Ningú no les veu per defecte, inclosos el propietari del workflow i els administradors de la instància. Quan algú necessita una execució, la desbloqueja a l'[Historial d'execucions](./execution-history.md), el servidor la desxifra per a aquesta única sol·licitud i el desbloqueig s'escriu al [Registre d'auditoria](./audit.md).

## Quan utilitzar-lo

Utilitzeu-lo per a workflows de producció les execucions dels quals porten dades que les persones no haurien de navegar: dades personals de formularis, xats i bústies, passos de recursos humans i nòmines, registres de pacients o clients, detalls de pagament. El workflow continua executant-se i conserva el seu historial; només el contingut està segellat, i obrir-lo és una decisió registrada en lloc d'un clic que qualsevol pot fer.

L'informe [Anàlisi del Workflow](./workflow-analysis.md) suggereix activar-lo quan un workflow sembla processar dades personals o es comparteix amb altres persones.

## Activar-lo

Obriu el workflow, desseleccioneu tots els nodes i activeu **Encrypt run history** al tauler **Properties** a nivell del workflow. Només el propietari del workflow el pot canviar; els col·laboradors en veuen l'estat. Cada canvi s'audita com a `workflow.run_history_encryption` amb `enabled=true` o `enabled=false`.

La configuració s'aplica a partir d'aquell moment:

- Les execucions escrites mentre està activat es xifren, sigui què les hagi iniciat: webhooks, triggers, cron, MCP, el Portal, els taulers, els widgets del dashboard i les execucions de prova de l'editor al canvas.
- Les execucions de sub-workflows iniciades per una execució xifrada també es xifren.
- Desactivar-lo no desxifra res. Les execucions registrades mentre estava activat continuen xifrades.

## Què s'emmagatzema

| Part de l'execució | S'emmagatzema com a |
|-----------------|-----------|
| Entrades, sortides | Xifrades |
| Sortides dels nodes, errors, crides a eines, detalls de revisió | Xifrats |
| Quins nodes es van executar, el seu estat i la seva durada | En clar, perquè les línies de temps, l'analítica i les alertes continuïn funcionant |
| Estat, hora d'inici, durada, trigger, instància | En clar, com en tota execució |

Mentre una execució encara està en curs, la fila del registre des de la qual la llegeixen les altres instàncies manté les seves entrades i resultats dels nodes segellats de la mateixa manera.

Una execució que espera en una [cua de simultaneïtat](./webhooks.md#concurrency-limit-and-queued-runs) o passa per la [distribució de càrrega](./cluster.md) també deixa una fila a la cua. Les seves entrades i la part de sortida del seu resultat es segellen amb la mateixa clau, i la instància que l'executa les desxifra en memòria.

La configuració abasta l'historial d'execucions. Les crides a LLM i Agent també es registren com a [Traces](../tabs/traces-tab.md), que es conserven per separat de l'historial d'execucions.

El xifratge és AES-256-GCM. Cada execució es segella amb una clau que pertany al propietari del workflow i es deriva d'un secret aleatori conservat per a aquell usuari. El secret s'embolcalla amb la `ENCRYPTION_KEY` del servidor, no el retorna mai cap API i es torna a xifrar amb la [rotació de claus](./security.md#rotating-the-key) com les credencials. Cada text xifrat està vinculat a la seva pròpia execució, així que no es pot copiar a una altra.

## Desbloquejar una execució

Les execucions xifrades mostren una icona de cadenat als dos diàlegs de l'historial. Seleccionar-ne una mostra **Encrypted run** en lloc de les seves dades.

1. Feu clic a **Unlock**.
2. Confirmeu al diàleg. Us indica que el vostre compte, el workflow, l'execució i l'hora s'escriuran al registre d'auditoria.
3. L'execució s'obre amb les seves entrades, sortides i resultats dels nodes durant la resta de la sessió.

Els diàlegs de l'historial no reben mai les dades d'una execució xifrada fins que es desbloqueja, així que no viatgen per la xarxa abans. El desbloqueig necessita com a mínim accés de lectura al workflow i s'audita com a `workflow.history_unlock` per a propietaris, col·laboradors i administradors per igual, amb els camps `permission` i `owned`. Un desbloqueig rebutjat s'audita amb `outcome=denied`.

Una execució bloquejada no es pot portar al canvas, ni amb **Bring to Canvas** ni fent-hi doble clic, fins que es desbloqueja. Un enllaç d'execució a una execució bloquejada pregunta primer **Open this encrypted run?**, i confirmar-ho és el mateix desbloqueig auditat.

La cerca de l'historial s'executa al servidor, que fa coincidir una execució xifrada només pel seu workflow, estat i trigger. Les execucions que heu desbloquejat en aquesta sessió també es fan coincidir pel seu contingut, al vostre navegador, als dos diàlegs de l'historial.

## Observar una execució en curs

Quan el canvas es connecta a una execució d'aquest tipus de workflow que encara està en curs o espera una [revisió](./human-in-the-loop.md), mitjançant **Open live**, un enllaç d'execució o seguint algú, primer pregunta **Watch this encrypted run?** (o **Open this encrypted run?** si està en pausa). Una execució que heu iniciat a l'editor i que es posa en pausa per a revisió també ho pregunta abans que el canvas continuï seguint-la. No es transmet res fins que confirmeu. La confirmació s'audita com a `workflow.live_run_unlock`, i l'execució es transmet llavors amb les seves entrades i resultats dels nodes, inclòs el resultat final. Qui ha iniciat una execució a l'editor la segueix directament.

[Heym Work](./heym-work.md) mostra les execucions xifrades de la mateixa manera a **Activity** i al **Quick Drawer**, i les desbloqueja a través del mateix pas auditat.

## Què omet les execucions xifrades

Tota la resta que llegeix el contingut de les execucions deixa fora les execucions xifrades i indica quantes n'ha deixat fora:

| Lector | Comportament |
|--------|----------|
| Chat `get_workflow_run_history` (també `heym_chat` sobre MCP) | Llista les execucions sense les xifrades, afegeix `encrypted_runs_skipped`; rebutja el detall d'una execució xifrada |
| Chat `get_recent_executions` | Deixa fora les execucions xifrades, afegeix `encrypted_runs_skipped` |
| [Node Heym](../nodes/heym-node.md) **Get Execution History** | Deixa fora les execucions xifrades d'`executions`, afegeix `encrypted_skipped` |
| URL d'estat de l'execució i MCP `heym_execution_status` | Retornen les sortides només a qui va iniciar l'execució, amb el `status_token` (MCP: `run_token`) que va retornar la seva resposta en cua; tota la resta rep l'estat amb `encrypted: true` i sense sortides |
| Entrades de mostra d'[Evals](../tabs/evals-tab.md) | Utilitza l'execució més recent que no està xifrada |
| Cerca de l'historial | Fa coincidir el nom del workflow, l'estat i el trigger de les execucions xifrades, mai el seu contingut |

Els recomptes i les durades continuen incloent les execucions xifrades, així que [Analytics](../tabs/analytics-tab.md), [Alertes](../tabs/alerts-tab.md) i els desglossaments per estat no canvien. La feina que continua una execució en pausa, com ara reprendre un [Human-in-the-Loop](./human-in-the-loop.md) o una cadena del [Tauler](../tabs/board-tab.md), desxifra al servidor per continuar i no mostra mai les dades.

## Relacionat

- [Historial d'execucions](./execution-history.md)
- [Registre d'auditoria](./audit.md)
- [Seguretat](./security.md)
- [Anàlisi del Workflow](./workflow-analysis.md)
