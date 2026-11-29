# Vhodné propojení PortalMCXI s RFU

## Začít jedním adaptérem

.NET RfuAdapter má poskytovat úzké operace: ověřit readiness, předat typovanou allowlisted práci, zjistit Run stav a načíst kompaktní výsledek. React nikdy nedostane RFU credential ani obecný shell endpoint.

Nejprve read-only status/evidence. Potom build/test a collectory; provozní změny až s příslušnými AC guardy. Transport vybrat podle skutečně dostupného RFU kontraktu na Contabo/HPA. Existence HTTP submit API zatím nebyla ověřena, takže se nevymýšlí konkrétní URL jako hotová služba.

Pokud vhodný veřejný HTTP kontrakt RFU chybí, použít existující intake/result adapter za interní hranicí, s mapováním na canonical RFU Queue. Nevytvářet druhou frontu v PostgreSQL Portalu. Případný HTTP bridge bude pouze adaptér existující autority.

## Request/result kontrakt – návrh

Požadavek nese project_id=PortalMCXI, request_id, Issue/Puzzle/work_id, SOURCE_SHA/BASE_SHA, EXPECTED_AUTHORITY, capability, trust, prioritu, idempotency key, resource estimate, policy_id a result destination. Tyto projektní položky je nutné kompatibilně namapovat na RFU kontrakt; nelze tvrdit, že dnešní dispatcher již všechny přijímá.

Výsledek nese RFU RUN_ID, request_id, source SHA, node/executor/model, status, RC, timestamps, artifact/checksum, kompaktní AI-info, detail-log pointer a handoff stav. Portal ukládá projekci pro zobrazení, nikoli vlastní autoritativní RFU stav.

Po timeoutu nejprve dohledat request/run podle idempotency key; nevytvářet duplicitní běh. Retry je stejná projektová spotřeba. Freshness ověřit při claim i těsně před mutací a publikací.

## Dva odlišné provozní toky

| Tok | Postup |
|---|---|
| Čtení dashboardu | React → .NET → uložená Portal data a omezená RFU status projekce |
| Práce na pozadí | oprávněný požadavek → RfuAdapter → RFU admission s 30% kvótou → Execution Hub → executor → evidence/result → normalizace do Portalu |

Collectory jsou Portal business funkce; RFU zajišťuje jejich plánování a provedení. Jeden scheduler, logický projektový účet, explicitní capability. Specializovanou SEN/VPN práci nesměrovat podle volného textu a neblokovat ji Portal úlohami.

## Bezpečnost a síť

RFU integrační rozhraní interní, autentizované, s allowlistem funkcí a minimálními scopes; deployment credential oddělený od dashboard read-only credential. Secret refs resolveuje existující bezpečná lokální autorita. Žádný credential v parametrech Queue/logu.

Portal veřejná UI/API za stávající proxy podle potvrzeného Contabo stavu. PostgreSQL a případný AI worker interní; nepublikovat DB port do internetu. Preferovat stejný origin pro `/api`, aby UI nemuselo mít natvrdo API doménu; finální NPM směrování ověřit před změnou.

## Důkazy před prvním běžícím propojením

1. Live RFU verze, zdrojové SHA, funkční kontrakt, identity a dostupný transport.
2. Vynucená project_id kvóta ≤30 %, atomické claimy a správná reakce na stale/unknown kapacitu.
3. Jeden bounded read-only Run, skutečná evidence od request až po výsledek a žádný secret leak.
4. Idempotentní retry a obnovení po timeoutu bez duplicit.
5. UI pravdivě rozlišuje CONFIGURED, READY, RUNNING, ERROR, STALE a UNKNOWN.

Převzaté JSON kontrakty jsou reference RFU, ne aktivní deployment konfigurace Portalu.

## Personal Control Center – čtecí a komunikační projekce (2026-11-28)

Návrh FASTTRACK A; zdrojová inventura RFU na 1a2b0cf9d538135506fc1ba098113f648a7ce535. RFU již deklaruje GET /api/queue, /api/work-lifecycle, /api/operations/orchestration-tree, /api/operations/task-cards, /api/operations/task-card, /api/operations/sessions, /api/operations/external-bindings, /api/operations/efficiency a /api/operations/unified-overview. Jde o source evidence, nikoliv potvrzení dostupnosti na Contabo/HPA. Viz [Execution Operations](https://github.com/rosimcxi/rfu/blob/1a2b0cf9d538135506fc1ba098113f648a7ce535/docs/web/EXECUTION_OPERATIONS.md).

RfuAdapter nejprve čte omezenou, autorizovanou projekci. Před nasazením ověřit runtime identitu, autentizaci, skutečné metody a schema odpovědi. Každý záznam má source, source_ref, observed_at, freshness, stav, reason_code a dostupnou identitu práce/evidence. UNKNOWN není nula ani OK; last_good a last_attempt zůstávají oddělené. Agregace nesmí zpřístupnit interní nebo osobní data neoprávněnému uživateli.

Cílový refresh: work/worker 30–60 s, projekty 2–5 min, kalendář 5 min, dokumentace po změně zdroje, výsledek po dokončení, osobní obsah podle existujícího rozvrhu. Hodnoty jsou návrhové SLO k ověření měřením, nikoli již nasazený plánovač. Ruční Refresh čte připravenou projekci a případnou autorizovanou bounded obnovu deduplikuje. Nevyvolává plošné collectory, AI inference ani nové dispatch bez podmínek. Při výpadku ukázat poslední validní data s časem, STALE a konkrétní důvod. Výsledky/odkazy se čtou přes existující evidence a storage handoff, žádný druhý cloud writer. Citlivá data se nezrcadlí bez příslušného souhlasu.

Komunikační cesta: uživatelské zadání -> schválený typovaný RFU intake -> canonical WORK_ID -> ACK/Run -> průběh -> výsledek/evidence -> čtecí projekce do Portalu. Dokud transport, kvóta a autorizace nejsou prokázány, zůstává odeslání BLOCKED/NOT_VERIFIED. Pouhé uložení zadání nebo vytvoření Issue není ACK ani execution. Použít existující global task card a canonical evidence; neimplementovat novou A24D frontu, scheduler či druhý registr. Dot/AI jsou konzumenti a asistenti, nikoliv nová transakční autorita. Oprávnění k mutaci vychází z existujících AC pravidel.
