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


## Personal Control Center — integrační cílový návrh 2026-11-28

`STATUS=PROPOSED; RESEARCH=2.1.0; NO_RUNTIME_ACTIVATION=YES`

### Jeden komunikační cyklus a jedna evidence

`Chat/authorized Portal action -> A24D / approved intake -> RFU-MAIN -> A24 / Execution Hub -> eligible worker/provider -> Run/Event/Evidence -> existing Storage/result receipt -> readback -> Chat / Portal / RFU Web`.

A24D je vstup/výstup, ne druhý scheduler ani bypass durable fronty. Přijetí není start a start není dokončení. Využít existující request_id/idempotency, WORK_ID (Queue Item), Global Task Card, revizi zadání, Session Registry, run a evidence identity, kde jsou dostupné v aktuálním kontraktu. Stav registrace relace není evidence běžící úlohy. Ztracený ACK řešit dohledáním existujícího požadavku, ne automatickým druhým dispatch; nejasný vedlejší účinek vyžaduje reconciliation. Live ChatGPT/MCP/issue-comment transport ani jeho oprávnění nejsou prokázány. Nikdy nezaměnit platný fingerprint nebo GitHub actor za autentizovaný ChatGPT principal.

Preferovat úzké autorizované čtecí projekce RFU Web z [Execution/Operations](https://github.com/rosimcxi/rfu/blob/main/docs/web/EXECUTION_OPERATIONS.md) a [Unified Execution](https://github.com/rosimcxi/rfu/blob/main/docs/automation/UNIFIED_EXECUTION_AND_TASK_MANAGEMENT_AUTHORITY.md). Ze zdroje jsou deklarované GET /api/queue, /api/operations/orchestration-tree, /api/operations/task-cards, /api/operations/task-card, /api/operations/sessions, /api/operations/external-bindings, /api/operations/efficiency a /api/operations/unified-overview. Skutečné dostupnosti, role, verze, síťové hranice a response schema ověřit na targetu; neslibovat neověřenou endpoint funkci. Portal nečte interní SQLite přímo. Read-only projekci lze připravovat bez RFU Portal dispatch; pokud čtení samo vyžaduje RFU job, platí 30% guard.

Kalendáře, plánovače, dokumenty, GitHub a autorizované cloudy připojovat přes jejich skutečné podporované čtecí kontrakty. Integrace nesmí obcházet scopes, kvóty, klasifikaci a storage policy. Metadata a povolené odkazy mají přednost před kopírováním obsahu. Osobní a citlivá pracovní data oddělit rolemi, kontextem, projekcí i cache; žádná veřejná RFU provozní data, secrets, neomezené shell/API proxy nebo živá SQLite synchronizace. Vypnutí integrace / odvolání oprávnění musí znepřístupnit příslušnou projekci. Před publikací neveřejného obsahu ověřit autentizaci a autorizaci, včetně přímých URL a API.

### Rychlý dashboard a čerstvost

Při otevření hlavní stránky číst připravený snapshot/projekci. Collectory aktualizují normalizované zdroje mimo HTTP request uživatele prostřednictvím povoleného existujícího plánování; nespouštět nový scheduler. Tlačítko Obnovit vše využije existující obnovu a rychle zobrazí poslední platná data, průběh a časy jednotlivých zdrojů. Současné refresh požadavky slučovat, pomalý/selhávající zdroj neblokuje celou stránku. Zobrazit STALE/UNKNOWN/PARTIAL a důvod, nikoli fiktivní nuly nebo online stav.

Navržené cíle, dosud neměřené: připravené hlavní UI p95 do 2 s při definovaném reprezentativním mobilním/desktop přístupu; ruční obnova dostupných zdrojů do 15 s (jinak průběžný status); běžná čerstvost projektových dat do 5 min. Intervaly jsou konfigurací podle možností zdroje a jeho rate limits: běhy 15–60 s, fronta/workery 30–60 s, projekty 2–5 min, kalendáře 5 min, dokumenty/výstupy 5–15 min, počasí 30 min, zprávy 30–60 min, finanční údaje podle času zveřejnění a licence, horoskopy denně, tatvy výpočtem podle času a ověřeného sunrise, ostatní reporty podle skutečného plánu. Každá položka má source_ref, observed_at, refreshed_at, freshness/status a reason; časy ukládat konzistentně, zobrazit v uživatelské zóně. Návrhová pole mapovat na existující datové smlouvy před implementací.

### Akceptační kontrola integrace

- Jeden skutečný WORK_ID je dohledatelný od zadání přes ACK, claim, start, výsledek, ověření, receipt a readback ve Webu/Portalu i dostupné chatové cestě. Bez ověřeného transportu používat pouze poctivě označený autorizovaný ruční handoff.
- Projekce na různých zařízeních se shodují v identitě, stavu a provenance; nezavádějí vlastní Queue ani druhý task status.
- Stale data, timeout, odvolaná oprávnění, nesprávná identita, kvóta, duplicita a outage vedou k bezpečnému stavu; cache nemění zdroj pravdy.
- Dokument a výsledek se otevře přes autorizovanou referenci; ověření přístupu, checksum/receipt a klasifikace; nedostupná evidence zůstane NOT_VERIFIED.
- 30% politika zůstává beze změny. Doložit atomické admission, vážený rozpočet včetně retry/child/AI, měření a fail-closed. Před PASS žádný Portal RFU job, ani obcházení přímým workerem.
- Rollback nové UI/projekce: deaktivovat novou navigaci/adaptér, zachovat předchozí funkce, nedotknout se canonical RFU stavu. DB migrace a produkční zásahy až s vlastní schválenou zálohou, rollbackem a AC.
