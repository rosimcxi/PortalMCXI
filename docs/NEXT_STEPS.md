# Doporučené pokračování

## Aktuální pokračování – 7. 10. 2026

MorningInfo a dashboard už jsou na main f6f5b4d. Neimplementovat je znovu. Místní opravy staršího importu jsou reconciliovány se současným modulem: viz [BASELINE_RECONCILIATION.md](BASELINE_RECONCILIATION.md). PR #4 je MERGED a CI na PR i výsledném main prošla. Nejbližší krok je doložit skutečnou kvótu RFU a čtecí přístup pro cílovou topologii. Persistenci, časované collectory, historii ranních/večerních zpráv a pylové informace teprve dokončit. Aktuální MorningInfo stále sbírá externí data při požadavku; cílové oddělení sběru od čtení není hotové.

## Pořadí

| Pořadí | Malá proveditelná část | Výstup a podmínka dokončení |
|---|---|---|
| 1 – P0 | Ověřit přístupy a rotovat údaje ze ZIPu u poskytovatelů | skutečná rotace bez publikace hodnot; nevydávat očištěný import za rotaci |
| 2 – P0 | Read-only sestava skutečného Contabo přes RFU | hostname/OS/HW, služby, Docker, porty, proxy, source HEAD, CI, DB identity a health; redigovaný souhrn a evidence; jen po splnění quota guardu |
| 3 – P0 | Obnovit sestavitelný backend baseline | opravit rozbité komentáře/deklarace, DTO a mapování; exact-head build PASS a smoke rout |
| 4 – P1 | Ověřit frontend baseline | npm ci/build, sjednotit Tailwind build, odstranit produkční závislost na dev serveru; existující UI zachováno |
| 5 – P1 | V existující RFU autoritě zajistit 30% projektový admission | souběh, vážená kapacita, retry a runtime omezení prokázány; předtím žádné RFU Portal joby |
| 6 – P1 | Jeden read-only RfuAdapter | bounded skutečný Run, source/node provenance a end-to-end výsledek |
| 7 – P1 | Portal perzistence a bezpečný profil uživatele | návrh schématu/migrací, autentizace; DB APPLY teprve po AC |
| 8 – P1 | První Info vertical slice | jeden zdroj počasí + astronomie → uložená data → /api/info/morning → UI s freshness |
| 9 – P2 | Měny a kovy | ověřené zdroje/licence, CZK/jednotky, historie a partial-failure chování |
| 10 – P2 | Osobní části | tatvy podle východu a lokality, validované datum narození, numerologie/kondiciogram označené dle významu |
| 11 – P2 | Sjednocený immutable deploy | potvrzená cílová topologie, záloha/rollback, image SHA, health a skutečný target test |
| 12 – P3 | AI souhrn ranního přehledu | provider-neutral RFU routing, nejlevnější schopný model, 30% účet, citace původních dat; Python/Redis až při doložené potřebě |

Zdrojové opravy lze připravovat izolovaně bez produkční DB změny. RFU práci nelze spustit, dokud není prokázán projektní limit. Nezávislá bezpečná příprava dokumentace pokračuje i při blockeru cíle.

## Zadání nejbližší práce

Původní zadání baseline bylo source dokončeno přes PR #4 a ověřeno dvěma CI běhy. Níže je jeho historický scope, nikoli pokyn tuto práci opakovat.\n\nDokončit PortalMCXI sestavitelný baseline z aktuálního main. Zachovat původní funkce a dokumentaci, použít docs/ARCHITECTURE_REVIEW.md jako vstupní nálezy, ověřit je na exact HEAD. Neprovádět Contabo deploy ani DB APPLY. Opravit pouze syntaxi, DTO kontrakty a build/frontend pipeline potřebné pro úspěšný lokální build/smoke. Před mutacemi a publikací revalidovat source a konkurenční práci. Výstup: celá změna, source SHA, skutečný test výsledek, známá omezení, další krok. Pokud se používá RFU, nejprve doložit 30% enforcement; jinak RFU dispatch zakázán.

## Otevřené informace

Live Contabo topologie, RFU transport a quota adapter, produkční autentizace, zdroje tržních dat a osobní profil. Křepice/Europe-Prague jsou kontext, ne náhrada ověřených souřadnic; datum narození nelze domýšlet.


## Aktualizovaný návrh plánu — Personal Control Center / Deep Research 2.1.0 (2026-11-28)

`STATUS=PROPOSED; OWNER=Roman; RESEARCH=PARTIAL; IMPLEMENTATION=NOT_STARTED_BY_THIS_CHANGE`

Níže uvedená posloupnost je kandidát nového plánu; po review a schválení zpřesňuje historické pořadí v tomto dokumentu, zachovává jeho bezpečnostní podmínky a neotevírá znovu již ověřené části baseline bez nové evidence. Cíl a rozsah vlastní [PROJECT_CONTROL.md](PROJECT_CONTROL.md), integrační smlouvu [RFU_INTEGRATION.md](RFU_INTEGRATION.md). Pracovní úkoly evidovat v existujících autoritách, ne v této tabulce jako paralelní frontě.

| Etapa | Priorita / odpovědnost | Závislosti a výstup / exit gate |
|---|---|---|
| F0 — dokumentace a výzkum | P0 / koordinace a review | Dohledat původní plné zadání 26/30/21; inventura dokumentace, Issues/PR, skutečné verze, plánovače, HW, cloud/AI služby a rizika; porovnání A/B/C a nezávislé review. Výsledek: zvolený scope a akceptace, source SHA a evidence, ne pouze prohlášení. |
| A1 — minimální funkční RFU | P0 / RFU #502, #272 | Ověřit runtime HPA/Contabo, verze, readiness, registry a aktuální dostupnost; po příslušných gatech RFU canary a skutečné vhodné úlohy, žádný Portal RFU job před quota PASS. |
| A2 — komunikační cyklus | P0 / RFU #502, #791 | Bezpečný autentizovaný A24D intake, durable ACK, idempotency, work/claim/start/run/result/receipt/readback; ztracený ACK a restart bez duplicity, zdrojový test nestačí. |
| A3 — trvalá automatizace | P0 / RFU #502 | Po schválených aktivacích doložit 48 h reprezentativní práce, GHA i worker cestu, nejméně dva způsobilé vykonavatele, recovery a měřený přínos dle #502. Nečeká na celý RFU 12.1.1 ani všechny HW. Release vede vlastní gate #823. |
| B0 — bezpečný Portal baseline | P0 / PortalMCXI | Ověřit rotaci historicky exponovaných údajů bez zveřejnění hodnot, autentizaci/autorizaci, current HEAD a Contabo/DB/proxy stav bezpečnou autorizovanou cestou. PR #4 historicky source/CI PASS; necvičit totéž bez změny vstupů. |
| B1 — Moje práce a plán, READ_ONLY | P0 / PortalMCXI + RFU #283 | Po bezpečnostní kontrole použít dostupné kanonické projekce; hlavní stránka s rozhodnutími, blokacemi, projekty, úkoly, schůzkami, prioritou, termíny, stavem, % jen s jmenovatelem, odkazy a refresh; shoda PC/tablet/mobil, žádné mock údaje jako živá data. |
| B2 — dokumentace, komunikace a výsledky | P1 / PortalMCXI + Storage/Session Registry | Autorizované zdrojové odkazy, verze, revize zadání/výsledků, katalog cloudu, dostupné odkazy relací a návrat ověřeného výsledku. Žádné přímé zrcadlení živých DB, soukromých chatů nebo neověřených dat. |
| B3 — osobní centrum a plánovače | P1 / PortalMCXI | Inventura aktivních/neaktivních/jednorázových/duplicitních reportů a vlastníků, kalendář, počasí, finance, aktuality, ranní/večerní přehledy, horoskopy/tatvy, Home Assistant. Collectory mimo request, business perzistence a bezpečný profil. |
| B4 — autorizované ovládání | P1 / PortalMCXI + RFU | Pouze po prokázané 30% kvótě, schváleném kontraktu a bezpečnostní akceptaci; typovaný allowlisted handoff a návrat výsledku. Bez nového scheduleru/registry/writeru. |
| F5 — efektivita a stabilizace | P2 / Process Coach/PES | Ověřit provider capabilities a omezení předplatných, použití existujícího GHA/AGY/Cline/Gemini/ChatGPT/Dot/firemní a lokální AI podle trust/cost/capability. Měřit ověřené dokončení, čekání, stáří blokací, využití, chyby a lidské zásahy. |

A a B jsou paralelní pracovní proudy, B1 nečeká na živý write transport A2; B4 závisí na A2 a quota PASS. Oprávnění, target readiness, reálné závislosti a nezávislý výzkum rozhodují o přesném pořadí. Před mutací musí být dokumentace schválena a ověřena její aktuálnost; zdrojová změna na větvi není produkční povolení.

### Porovnání variant k nezávislému review

- A: rozšířit RFU Web jako rychlý technický mezistav (reuse, méně UI integrace; slabší osobní/business část).
- B: PortalMCXI hlavní uživatelský portál, RFU Web detailní technický subsystém (preferovaný dlouhodobý kandidát, náklady na projekce a bezpečnostní hranici).
- C: externí dashboardy/plánovače (jen při doložené výhodě, bez druhé RFU authority, s vyhodnocenými náklady a privacy).
- Pracovní doporučení A -> B. Hotovo %, dosud strávený čas a zbývající čas u A/B/C zatím NEZMĚŘENO/NELZE SPOLEHLIVĚ ODHADNOUT: chybí jednotná acceptance baseline, runtime inventura a odhady práce. Po F0 uvést per variant jmenovatel, skutečně měřený čas, interval s předpoklady a oddělené čekání na schválení.

### Evidence a otevřené mezery z 28. 11.

- RFU #915 a #916 merged; zdrojové testy/CI podle PR, ne živá aktivace. #823 a #914 DRAFT; #911 fail-closed preflight; ověřovat current SHA před prací.
- Portal: [App.jsx](../frontend/src/App.jsx) jednoduchý root pohled; [MorningInfoService](../backend/PortalMCXIBackend/Services/MorningInfoService.cs) volá externí zdroje při requestu; [UkolnicekEndpoints](../backend/PortalMCXIBackend/Endpoints/UkolnicekEndpoints.cs) používá in-memory ukázkovou kolekci. Tyto nálezy nepředstavují runtime test. Reuse existující Info modul, ne automaticky duplicitu.
- Historický zdroj [ARCHITECTURE_REVIEW.md](ARCHITECTURE_REVIEW.md) upozorňuje na rotaci údajů; aktuální rotace, autentizace, Contabo deployment, DB, RFU readback a runtime kvóta NOT_VERIFIED.
- Bodový audit automatizací ukazuje potřebu konsolidace. Inventura dalších poskytovatelů a úplný seznam plánů, stejně jako plné zadání výzkumu a nezávislé AI review zůstávají otevřené; bez vymýšlení chybějících položek.
- Navržené UX/SLO viz [RFU_INTEGRATION.md](RFU_INTEGRATION.md). Procento a termín vypočítávat až z explicitních kriterií, stavu a kapacity; SOURCE_MERGED/TESTED_CI != TESTED_TARGET != ACCEPTED. Výzkum ani tato dokumentace neprokazují živý dispatch, deploy, automatizační běh či produkční připravenost.

### Test a návrat

F0 dokumentační review: odkazy, vlastníci, shoda s ROOT/RFU kontrakty, zachování historie a 30% politiky, scope a úplnost zadání; následně focused test per změněný kontrakt. B1 ověřit shodu zdroj/projekce, fresh/stale/partial, mobil/desktop, read-only/no-write a autorizaci, výkonnost až na měřeném cíli. A2/A3/B4 použít failure cases a evidence dle #502 a integrační smlouvy. Při FAIL zastavit závislou aktivaci, zachovat předchozí baseline, nezahajovat duplicitní práci; návrat dokumentačního kandidáta samostatným revertem po review, runtime rollback pouze podle platných provozních smluv a AC.
