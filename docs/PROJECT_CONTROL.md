# Řídicí dokument PortalMCXI

DOCUMENT_ID=PORTALMCXI-CONTROL
STATUS=CURRENT
DECISION_SOURCE=Roman / zadání 2026-10-03

## Autority a hranice

Roman → ROOT → příslušná domain authority → Issue → Puzzle → Run → Evidence.

GitHub `rosimcxi/PortalMCXI` je zdrojová autorita Portalu. GitHub `rosimcxi/rfu` je zdrojová autorita RFU. Execution Hub rozhoduje o umístění práce; RFU Automation vlastní časování a závislosti, RFU AI poskytovatele/modely, RFU Identity identity a lokální konfiguraci. Portal tyto služby používá, nekopíruje jejich runtime.

RFU completion authority #553 je existující autorita dokončení RFU, není náhradou projektových úloh Portalu. Již CLOSED/MERGED/SUPERSEDED práci znovu neotevírat bez nového doloženého problému.

## Závazný limit

Portal používá maximálně 30 % RFU. Podrobnosti a současná mezera ve vynucení jsou v [RFU_RESOURCE_POLICY.md](RFU_RESOURCE_POLICY.md). Jde o strop, nikoli rezervaci či povinnost spotřebovat 30 %.

## Stav projektu

| Oblast | Stav | Důkaz / omezení |
|---|---|---|
| Zdrojové soubory a dokumentace ZIPu | Import publikován | import 10ead2e; MorningInfo main f6f5b4d; docs/IMPORT.md |
| RFU řídicí dokumentace | Referenční snímek | docs/rfu/SOURCE_MANIFEST.json |
| React/Vite/Tailwind | Ve zdrojích | frontend/package.json |
| .NET 10 | Ve zdrojích | backend/PortalMCXIBackend/PortalMCXIBackend.csproj |
| PostgreSQL 16 | Deklarováno v Compose | skutečný server zatím UNKNOWN |
| Build a základní API | SOURCE MERGED + TESTED_CI | PR #4; main 74b61cd; runs 37656581244 a 37656849872 SUCCESS; target UNKNOWN |
| Stav Contabo a veřejné služby | UNKNOWN | nutný read-only audit přes RFU |
| Kvóta RFU 30 % | Politika definována; runtime PENDING | bez důkazu vynucení RFU práci nespouštět |
| Nasazení | Neprovedeno tímto importem | DB a produkce se nemění |

## Směr InfoPortalu

Info bude modul téhož Portalu s agregací `/api/info/morning`: počasí, USD/CZK, EUR/CZK, zlato/stříbro v Kč/g, astronomie a osobní informace. Collectory oddělit od čtení dashboardu; historie a freshness se evidují. Odběr dat nesmí vznikat při každém načtení stránky.

Tatvy navázat na skutečný místní východ Slunce. Numerologie, tatvy a kondiciogram jsou osobní/esoterický obsah, nesmějí být prezentovány jako vědecká diagnostika zdraví.

.NET zůstává hlavní business API, PostgreSQL úložiště, React frontend. AI směruje RFU podle schopností, ceny a dostupnosti; Python worker případně interně. Bootstrap ani další backend nepřidávat bez konkrétního důvodu a rozhodnutí.

## Rozcestník

- [Pravidla vývoje](DEVELOPMENT.md)
- [Ověření sestavitelného základu](BASELINE_VALIDATION.md)
- [Limit zdrojů RFU](RFU_RESOURCE_POLICY.md)
- [Převzatá dokumentace RFU](rfu/README.md)
- [Evidence importu](IMPORT.md)
- [Původní dokumentace](../Dokumentace.md)
- [Původní popis nasazení](../PortalNasazeni.md)
- [Projektové instrukce](../AGENTS.md)

Staré návody pro Azure/systemd/PM2/Docker a generovací skripty jsou podklady. Před jejich použitím je nutné ověřit aktuální skutečnost; žádný z nich tímto přenosem nebyl potvrzen jako produkční postup.


## Cílový stav Personal Control Center — návrh k review 2026-11-28

`RESEARCH=2.1.0; STATUS=PROPOSED; SOURCE_DECISION=Roman/chat 2026-11-28; RUNTIME_ACTIVATION=NO`

### Cíl a kritérium úspěchu

PortalMCXI se rozvíjí jako společné pracovní a osobní řídicí centrum. Uživatel z PC, Macu, tabletu i mobilu najde aktuální plán, práci, schůzky, rozhodnutí, stav projektů, výsledky a osobní informace; nemusí pro zjištění stavu práce obcházet jednotlivé chaty a technické dashboardy. Prioritou je co nejrychleji získat prakticky použitelný mezistav a zvyšovat počet skutečně ověřených výsledků. Nečekat na dokončení celého RFU 12.1.1 nebo všech workerů.

První mezistav je decision-first, READ_ONLY, používá existující RFU Web a ověřené projekce. Cílový kandidát je PortalMCXI jako hlavní uživatelský rozcestník a RFU Web jako technický detail. Výběr je předběžný do dokončení výzkumu a nezávislého review. Nevzniká třetí řídicí aplikace, druhý RFU scheduler, Queue, registry ani další storage writer. Cíl nenahrazuje původní schválené funkce Portalu.

### Obsah a navigace

| Stránka / dashboard | Obsah a vlastník |
|---|---|
| Moje práce a plán (výchozí) | Dnešní a týdenní úkoly, schůzky, rozhodnutí, blokace, priority, termíny, dvouhodinové bloky, aktuální projekty a poslední ověřené výsledky. RFU work/task truth a kalendář jako vlastníci údajů. |
| Komunikační centrum | Evidované relace a odkazy, zadání, revize, potvrzení převzetí, výsledky, schválení, další krok; přes A24D a existující Session Registry / Global Task Card, nikoli kopie všech chatů nebo neověřený stav. |
| Projekty a vývoj | RFU 12.1.1, PortalMCXI, A24/A24D, RFU Web, AI Knowledge, dokumentace a další povolené projekty. Akceptační kritéria, závislosti, termíny, progress s jmenovatelem, odkaz na Issue/PR/Run/Evidence. |
| Automatizace | Plánovače, periodické přehledy, stav a historie, poslední a příští běh, vlastník, duplicity, rozlišení skutečného běhu od registrace. |
| Hardware a služby | Kapacita, heartbeat, workery, tunely, AI providery, využití; drill-down do RFU Web, ne vlastní registry. |
| Dokumentace | Řídicí dokumenty, manuály, postupy, činnosti, zadání, verze, vlastník, stav a canonical odkazy. |
| Cloudové výstupy | Katalog autorizovaných zadání a výsledků, evidence, odkazy na neměnné revize a receipt/checksum, ne druhý cloud writer. |
| AI Knowledge | Autorizované znalosti, snippety, výzkumy, manuály, poučení z práce. |
| Aktuality | Technologické, databázové, AI a další uživatelsky vybrané tematické přehledy s datem a zdrojem. |
| Ranní a večerní informace | Počasí, měny, kovy, astronomické údaje, historie, pylové informace a připravené souhrny. |
| Horoskopy a tatvy | Osobní zájmový obsah, tatvy s reálným lokálním východem Slunce, numerologie/kondiciogram; nezaměňovat za vědu nebo zdravotní predikci. |
| Domácnost | Autorizovaný Home Assistant stav, zařízení, energie a pravidelné přehledy. |
| Efektivita | Process Coach/PES, počet verified completions, stáří blokací, čekání, chybovost, náklady a měřená úspora času. |
| Nastavení a bezpečnost | Profil, preference, zdroje, jejich oprávnění a dostupnost, audit, konfigurace a předplatné. |

Všechny dřívější požadované pravidelné přehledy je nutné dohledat, včetně neaktivních plánovačů. Neaktivní, nahrazené, duplicitní a jednorázové plány se označí, nikoli automaticky obnoví. Citlivé pracovní oblasti se zobrazují pouze v povoleném pracovním kontextu; žádné citlivé firemní údaje do osobní části ani osobního cloudu bez platného oprávnění.

### Datový a provozní model

Zachovat .NET 10, React/Vite/Tailwind, vlastní PostgreSQL pro business data Portalu. RFU je autorita vykonávání práce; A24 je automatizační cesta, A24D vstupní/výstupní komunikační cesta, Execution Hub placement, GitHub projektové zdroje, existující Storage/Global Task Card zadání/výsledky, kalendář autorita schůzek. Portal může držet cache/projekce a preference, nikoli druhý transakční RFU stav. ChatGPT/Dot a ostatní AI mají role podle prokázaných schopností a oprávnění, nikoli podle deklarované integrace. Nevyžadovat automatické čtení všech soukromých chatů.

Navazující smlouva: [RFU_INTEGRATION.md](RFU_INTEGRATION.md). Etapy, akceptace a výzkumné mezery: [NEXT_STEPS.md](NEXT_STEPS.md). Kapacitní guard: [RFU_RESOURCE_POLICY.md](RFU_RESOURCE_POLICY.md). RFU doménové vazby: [#283](https://github.com/rosimcxi/rfu/issues/283), [#502](https://github.com/rosimcxi/rfu/issues/502), [Unified Execution](https://github.com/rosimcxi/rfu/blob/main/docs/automation/UNIFIED_EXECUTION_AND_TASK_MANAGEMENT_AUTHORITY.md), [Execution/Operations](https://github.com/rosimcxi/rfu/blob/main/docs/web/EXECUTION_OPERATIONS.md).

Tento dodatek je dokumentační kandidát, nikoli runtime aktivace ani potvrzení všech výsledků výzkumu. K plnému review je potřeba dohledat úplné zadání 2.1.0 (26 oblastí, 30 kapitol, 21 výstupů), nikoli deklarovat pokrytí z pouhého souhrnu.
