# Změny forku pet84/open-webui (Airis Chat 3.0)

Technické poznámky k úpravám forku proti upstreamu Open WebUI – co se při merge řešilo a které patche se musí
zachovat. Uživatelský přehled novinek (česky) je v `CHANGELOG.md` v sekci „Co je nového“ – ten se ukazuje
v okně po aktualizaci, proto sem patří technika a tam lidská řeč.

## [0.14.0] - 2026-12-08

- Merge upstream `v0.14.0` (tag) přímo z naší `v0.13.3` – přeskočili jsme `0.13.4` a `0.13.5` jako samostatné fork
  verze, mergovalo se najednou (1323 commitů). **13 nových migrací**, jeden head `3b7e1c9a5f20` (hash API klíčů –
  `irreversible`, ukládá jen SHA-256 + hint `sk-…abcd`). `0.13.5` navíc přesouvá historii chatu do vlastní tabulky
  zpráv (`5e7a2c9d4b13`) – velká konverze dat při startu. **Záloha DB před nasazením povinná.**
- Konflikty: `Dockerfile`, `backend/open_webui/main.py`, `backend/open_webui/routers/openai.py`,
  `backend/open_webui/utils/middleware.py`, `CalendarSidebar.svelte` (modify/delete),
  `src/routes/(app)/calendar/+page.svelte`, `static/static/apple-touch-icon.png`, cs-CZ.
- `Dockerfile`: upstream změnil `ENV NODE_OPTIONS=...` na prázdný `ARG NODE_OPTIONS` (nastavuje CI přes
  `--build-arg`). Dali jsme `ARG NODE_OPTIONS="--max-old-space-size=6144"` → zachovává náš default, ale lze přepsat.
- `main.py`: vedle našich `UMAMI_WEBSITE_ID`/`UMAMI_SCRIPT_URL` přidán upstream `MALLOC_RELEASE_THRESHOLD`/
  `MALLOC_TRIM_INTERVAL` (nové nastavení uvolňování paměti po špičkách – relevantní pro náš RAM-omezený server).
- `routers/openai.py`: náš `apply_cached_context` import ponechán vedle nového `bearer_auth_header`.
- `utils/middleware.py`: upstream **přesunul** blok `skill_tools_enabled` preload (a přidal nový `preload_memory`
  blok) z místa před `normalize_messages_for_model` na místo až za kompakcí kontextu. Náš patch (pipe funkce
  Google Gemini/NZÚ – skrytý kontext do system promptu místo `tool_calls`/role `tool`) byl **přesunut na nové
  místo** za `preload_skills`, jinak beze změny. Import `airis_chyby.cesky_kredit` zkombinován s rozšířeným
  `utils.memory` importem (`get_memory_folder`, `memory_context_enabled`).
- `CalendarSidebar.svelte` smazán (upstream kalendář kompletně přepsal – `Calendar.svelte` wrapper, CalDAV sync,
  denní/týdenní pohled, sdílení kalendáře); fork v tomto souboru nikdy nic neměnil → smazání přijato bez náhrady.
  `calendar/+page.svelte` vzat celý z upstreamu (tenký wrapper `<Calendar />`) – fork zde také nic neměnil.
- `static/static/apple-touch-icon.png`: binární konflikt, ponechána naše verze (Airis branding), upstream měnil
  svou vlastní ikonu.
- `backend/requirements.txt` / `pyproject.toml`: upstream **odstranil `unstructured`, `preshed`, `pypandoc`**
  (nahrazeno vestavěnými čtečkami EPUB/ODT/MSG) – ověřeno, že `unstructured`/`pypandoc` už nikde v kódu nejsou
  importované, náš pin `preshed==3.0.13` (transitivně přes `unstructured`→spaCy) je tím pádem zbytečný a smazán
  spolu s nimi. `google-genai==1.66.0` (fork patch, Google pipe funkce) beze změny přežil merge. `fastapi`
  0.136.3→0.163.2, `redis` 8.0.1→8.2.0 (jen verze, žádné API změny v našem kódu).
- cs-CZ: sloučeno skriptem (`merge_i18n.py`) – klíčová sada z upstreamu (5659 klíčů), naše existující hodnota má
  přednost (4525 klíčů), 1134 nových klíčů doplnil upstream svým vlastním CZ překladem, 196 našich klíčů zaniklo
  (upstream přejmenoval/restrukturalizoval, hlavně `settings.admin.images.*` reorganizace). Placeholdery `{{...}}`
  ověřeny beze skutečných neshod (greeting klíče `chat.placeholder.greeting.*` mají `{{name}}` jen v hodnotě, to je
  normální).
- Fork patche beze změny (allow-modals, cached_context, create_skill/update_skill_files list[dict], airis_chyby,
  iframe, Umami, google-genai, CalendarSidebar/UserMenu zmíněno výše, b7c8d9e0f1a2, pipe kontext).
- Pozn.: lokální větev `upgrade-v0.12.5` byla zastaralá (nikdy nedotažená) – skutečná `main`/`origin/main` byla už
  na `v0.13.3`. Tento merge tedy skutečně skočil 0.13.3 → 0.14.0, ne 0.12.5 → 0.14.0.
- **⚠️ Nová past: `backend/requirements.txt` od 0.14.0 už neřídí instalaci balíčků.** Dockerfile nově instaluje
  přes `uv pip install --require-hashes -r requirements.lock` (`backend/requirements.lock` /
  `requirements-slim.lock`, hash-pinned, generují se `backend/update-locks.sh`). Náš `google-genai==1.66.0`
  pin v `requirements.txt` sice merge přežil beze změny, ale do `.lock` se automaticky nepropsal → `pip`
  si balíček v image nikdy nenainstaloval → **6 Google pipe funkcí (Gemini pipeline, 5× Notebook/NZÚ) se po
  nasazení samy deaktivovalo** (`ImportError: cannot import name 'genai' from 'google'`, stejný vzorec jako
  0.11.4 – viz release-flow bod 6b). Oprava: `uv pip compile requirements.txt --universal --python-version
  3.12 --generate-hashes --no-header --quiet --override <(echo "torch; python_version < '0'") -o
  requirements.lock` (process substitution `<(...)` na Windows/Git Bash s `uv` nefunguje –
  `error: File not found: /proc/.../fd/63` – použít soubor místo `<(...)`), pak `python3 lock-licenses.py`
  (stahuje licence z PyPI, chvíli trvá). Vedlejší efekt resolveru: `tenacity` 9.2.1→9.1.4 a `websockets`
  17.4→16.1.1 (google-genai má přísnější horní meze) – očekávané, ne regrese.
  **Při každém příštím merge zkontrolovat, že `google-genai` je v `requirements.lock`** (`grep
  "^google-genai" backend/requirements.lock`), jinak se pipe funkce znovu potichu deaktivují.
  `lock-licenses.py` píše JSON s CRLF na Windows (viz [[python-na-windows-pise-crlf]]) – před commitem
  normalizovat na LF.
- Po nasazení opravy nutno v Administraci ručně zapnout zpět (`is_active=1`) všech 6 deaktivovaných funkcí –
  samy se nezapnou.

## [0.13.3] - 2026-11-09

- Merge upstream v0.13.3 (tag), bez konfliktů, bez migrací, beze změn requirements. Upstream měnil jen pt-BR,
  cs-CZ beze změny (4721 klíčů, 100 %).
- `Dockerfile`: upstream přidal `command -v ollama` jen do větve `USE_OLLAMA=true`; náš `NODE_OPTIONS` 6144 zůstal.
- `utils/middleware.py` upstream upravil (reasoning_format u `convert_output_to_messages`) – naše pojistka pro pipe
  modely (skrytý kontext do system promptu) zůstala nad tím beze změny.
- Fork patche beze změny (allow-modals, cached_context, create_skill/update_skill_files list[dict], airis_chyby,
  iframe, Umami, google-genai, NODE_OPTIONS, CalendarSidebar, UserMenu, b7c8d9e0f1a2, pipe kontext).

## [0.13.2] - 2026-11-08

- Merge upstream v0.13.2 (tag; obsahuje i 0.13.0 a 0.13.1). **6 nových migrací** (`6a23bd107e54` chat view state,
  `6f8c2a91d4e7` tool is_active, `8bc7e5a902d1` auth session, `9f6c2a8d1b43` indexy kanálů, `c41f8d9e2a10` komentáře,
  `e42c8f710a36` schránka upozornění), řetěz má jeden head `9f6c2a8d1b43` → před nasazením záloha DB.
- Konflikty: `utils/middleware.py` (import `cesky_kredit` vedle nového `recall_memories`/`MCPAppResult`),
  `routes/+layout.svelte` (import Umami vedle nového Tether), ikony v `static/static/` (ponechány naše), cs-CZ.
- cs-CZ: 4721 klíčů, 371 nových (185 přeložil upstream, 186 doplněno – Git panel, terminál, editovatelný Excel,
  hlasové poznámky, automatická oprávnění nástrojů, Tool Search, hranice plného textu), 100 %, placeholdery sedí.
- **Nový fork patch – `utils/middleware.py` u `initial_output`:** od 0.13.1 jde paměť, seznam dovedností a seznam
  připojených znalostí jako skryté výsledky nástrojů (assistant `tool_calls` s prázdným textem + role `tool`).
  Naše Google pipe funkce (`google_notebook*`, `google_gemini_pipeline`) si zprávy převádějí samy: asistent s `""`
  → prázdný textový part pro Gemini (riziko 400), `tool` → `user`. Pro modely s `pipe` proto skrytý kontext
  vkládáme do system promptu jako v 0.12 a do konverzace ho neukládáme. Při merge zachovat.
- Změny chování k ohlídání: přílohy se při nativním volání nástrojů už nepřednačítají (`file_context` default false) –
  agenti s uloženým `file_context: true` (všichni AIRIS-* dle zálohy 9/2026) se chovají postaru; base modely bez
  uložené schopnosti ne. `RAG_TOP_K` 3 → 10 a `CHUNK_SIZE` 1024 jen pokud nejsou uložené v DB. Limit kol nástrojů
  1024 a podagenti bez limitu (filtr `limity_ai` hlídá cenu za den, ne počet kol).
- Fork patche beze změny (allow-modals, cached_context, create_skill/update_skill_files list[dict], airis_chyby,
  iframe, Umami, google-genai, NODE_OPTIONS 6144, CalendarSidebar, UserMenu, b7c8d9e0f1a2).

## [0.12.5] - 2026-10-29

- Merge upstream v0.12.5 (tag), bez nových migrací (upstream jen upravil `b7c8d9e0f1a2`, naše idempotentní verze ponechána).
- Konflikty: `chat/Messages/ToolOutputFile.svelte` (upstream přejmenoval `TerminalOutputFile.svelte`; fork soubor neměnil →
  vzata upstream verze) a cs-CZ.
- cs-CZ: 4350 klíčů, 146 nových přeloženo (stránky v poznámkách, relace v analytice, výměna klíče API, údaje od
  poskytovatele u modelů), upstream tentokrát nové české texty nedodal, 100 %. Terminologie: Session → Relace,
  Sub-agent → Podagent, Trace → Průběh.
- `ENABLE_SKILL_LAZY_LOADING` dál funguje (middleware beze změny podmínky).
- Fork patche beze změny (allow-modals, cached_context, create_skill list[dict], airis_chyby, iframe, Umami,
  google-genai, NODE_OPTIONS, CalendarSidebar, UserMenu, b7c8d9e0f1a2).

## [0.12.4] - 2026-10-25

- Merge upstream v0.12.4 (tag), bez nových migrací. Nasazeno přímo z 0.12.2 – větev 0.12.3 se do produkce nedostala,
  obě verze jdou ven najednou.
- Konflikty: `backend/requirements.txt` a `pyproject.toml` (náš `google-genai==1.66.0` ponechán, `aiohttp` 3.14.5
  a `mcp` 2.3.0 z upstreamu), cs-CZ.
- cs-CZ: 4205 klíčů, 81 nových (73 přeložil upstream, 8 doplněno – skryté modely, viditelné ovládací prvky, LDAP doména,
  shrnutí zhuštěného kontextu), 100 %.
- **`ENABLE_SKILL_LAZY_LOADING=true`** (env v Coolify, při prvním startu se zapíše do DB jako `skills.lazy_loading.enable`;
  dál se přepíná v Administrace → Obecné). Dovednosti připojené k modelu a zapnuté v nabídce + se modelu jen vypíšou
  (název + popis) a načte si je nástrojem `view_skill`; zmínka lomítkem (`/prezentace…` → `<$id|název>`) se načte hned.
  Důvod: od 0.12.3 by se připojené dovednosti posílaly celé s každou zprávou → NZÚ agenti s `shrnuti-na-3-body` by
  odpovídali jen třemi odrážkami a každá zpráva by byla dražší. Se zapnutým líným načítáním zůstává chování jako v 0.12.2,
  odpojovat dovednost není potřeba. Modely bez vestavěných nástrojů (function calling „legacy“) dostanou dovednosti
  dál celé – upstream fallback.
- Upstream změny, které Airis neovlivní (ověřeno v DB): Direct Integrations vypnuté vypíná i uživatelské tool servery
  (žádný uživatel žádný nemá), Docker obraz na Pythonu 3.12 / Debian 13 (požadavky funkcí jsou bez pinů).
- Fork patche beze změny (allow-modals, cached_context, create_skill list[dict], airis_chyby, iframe, Umami,
  google-genai, NODE_OPTIONS, CalendarSidebar, UserMenu, b7c8d9e0f1a2).

## [0.12.3] - 2026-10-16

- Merge upstream v0.12.3 (tag), bez migrací. Nový krok `npm run crypto:verify` před buildem (šifrované kanály);
  lokálně na Windows padá na cestě `C:\C:\…`, v GitHub Actions (Linux) běží.
- cs-CZ: 4124 klíčů, 16 konfliktů vyřešeno (naše překlady zachovány), 86 nových textů přeloženo (hledání v pracovním
  prostoru, šifrované chaty, porovnání, komentáře v dokumentech), 100 %.
- **Nový fork patch: česká hláška při došlém kreditu** (`utils/airis_chyby.py`, `cesky_kredit()`), volaná v
  `middleware.py` (`get_message_error_content` + nestreamovaná chyba) a `main.py` (chyba zpracování dotazu).
  OpenRouter 402 („requires more credits“), OpenAI `insufficient_quota` / „exceeded your current quota“,
  Google „spending cap“ (openai-compatible připojení). Původní text se dál loguje. Při merge zachovat.
- ⚠️ Upstream změna: dovednosti připojené k modelu se teď posílají celé s každou zprávou (dřív jen název/popis).
  Dovednost `shrnuti-na-3-body` je připojená k NZÚ agentům → odpovídali by jen třemi odrážkami; vyřešeno v 0.12.4
  zapnutím `ENABLE_SKILL_LAZY_LOADING` (odpojovat netřeba).
  `artefakt` zůstává (je podmíněná, 732 znaků).
- Fork patche beze změny (allow-modals, cached_context, create_skill list[dict], iframe, Umami, google-genai, NODE_OPTIONS).

## [0.12.2] - 2026-10-14

- Merge upstream v0.12.2 (tag), bez migrací.
- cs-CZ: 4038 klíčů, 2 nové přeloženy (Ponechat obojí v porovnání revizí), 100 %.
- Fork patche beze změny (allow-modals, cached_context, create_skill list[dict], iframe, Umami, google-genai, NODE_OPTIONS).

## [0.12.1] - 2026-10-14

- Merge upstream v0.12.1 (tag).
- cs-CZ: sloučeno s upstream (4036 klíčů), 126 nových textů přeloženo (Aplikace v kanálech, porovnání revizí, export .skill), terminologie forku zachována (100 %).
- Oprava VRM 0.x avatara: fork patch z 0.12.0 odstraněn, upstream to opravil sám (#32270) — obě opravy dohromady by se sčítaly a build by padal na dvojí `const mirror`.
- `package-lock.json` převzat z upstreamu (fork měl nekonzistentní `eol` 0.9.2 s odkazem na 0.9.1).
- Fork patche beze změny: tisk z náhledu artefaktu (`allow-modals`), `cached_context`, `create_skill`/`update_skill_files` s `list[dict]`, iframe cookies/CSP, Umami, CalendarSidebar i18n, UserMenu, `google-genai`, `NODE_OPTIONS`, idempotentní migrace `b7c8d9e0f1a2`.

## [0.12.0] - 2026-10-10

- Merge upstream v0.12.0 (tag).
- cs-CZ: sloučeno s upstream (3910 klíčů), 184 nových textů přeloženo, terminologie forku zachována (100 %).
- `google-genai==1.66.0` dál v `backend/requirements.txt` (pipe funkce Google).
- Fork patche beze změny: iframe cookies/CSP, Umami, CalendarSidebar i18n, UserMenu bez "Admin Settings", `NODE_OPTIONS` v Dockerfile.
- Oprava hlasového avatara: postavy VRM 0.x (většina z VRoid Hubu) stály s rukama nahoře — vestavěná póza teď převádí osy jako three-vrm-animation (`voice-avatar-renderer.ts`).
- Náhled artefaktu (boční panel) má v sandboxu i `allow-modals`, aby šel z HTML artefaktu vyvolat `window.print()` — tlačítko „Uložit jako PDF“ v prezentacích z dovednosti Prezentace ArchEnergy (`Artifacts.svelte`). Ctrl+P v náhledu tiskl celé okno Airisu.
- cs-CZ: popisek příkazu `/skills:create` už netvrdí „terminálová dovednost“ (terminál nepotřebuje).
- Oprava Google pipeline agentů (NZÚ boty, Google Notebook, Gemini): nové vestavěné nástroje `create_skill` a `update_skill_files` měly parametr typu `list[Pydantic model]`, který google-genai neumí převést → každá odpověď končila „Failed to parse the parameter operations". Parametry jsou teď `list[dict]` (validace zůstává v `Skills`).
- Nový vlastní parametr agenta `cached_context` (`{"url": …, "prefix": …}`): znalostní báze z URL se vloží úplně na začátek system promptu, u Claude přes OpenRouter se značkou `cache_control` (cache 5 min → opakované dotazy za ~desetinu). Řešeno v routeru (`utils/cached_context.py`), protože filtry a middleware přidávají text (datum s časem, paměť) na začátek systémové zprávy a slévají ji do řetězce. Pro NZÚ agenty na Claude Haiku.

## [0.11.4] - 2026-09-21

#### Added

- **Český překlad dorovnán na 100 %.** Upstream 0.11.4 rozšířil cs-CZ na 3552 klíčů a sám doplnil ~1900 dosud prázdných; fork přeložil zbylých 92 nových klíčů (porovnání souborů, obrázek na pozadí modelu, dovednosti z terminálu, vyhledávač Staan, nápovědné dotazy). Terminologie forku (Konverzace, Instrukce, Tvorba Agentů) zachována — 200 klíčů drží náš překlad před upstreamem.

#### Changed

- **Upstream merge 0.11.4** (327 commitů). **Žádné nové migrace** — upstream jen přepsal idempotentní `b7c8d9e0f1a2_add_last_read_at_to_chat.py` (převzato), schéma DB beze změny, záloha nebyla nutná. Migrační chain ověřen: jeden head `d4c1a8e37b62`, 58 revizí. Konflikty pouze v `main.py` (klíč `umami` + nový `i18n` v `/api/config`) a `cs-CZ/translation.json`.
- Fork patche ověřeny beze změny: Node heap 6144 v `Dockerfile` (upstream svůj `NODE_OPTIONS` zakomentoval — náš zůstává), iframe embedding (`env.py`, `security_headers.py`), Umami (`config.py`, `main.py`), `$i18n.t()` v kalendáři, `UserMenu.svelte` bez „Admin Settings", vlastní favicony, vypnuté upstream CI workflows.
- Obraz se dál staví bez `USE_SLIM` (standardní obraz; upstream ho zmenšil o ~170 MB).

#### Fixed

- **Vrácen balík `google-genai==1.66.0`** (`backend/requirements.txt`, `pyproject.toml`). Upstream 0.11.4 ho z obrazu vyhodil jako nepoužívaný, ale šest pipe funkcí Airisu (Google Gemini Pipeline, Google Notebook, NZÚ boty) ho importuje — po prvním nasazení 0.11.4 se při startu všechny samy deaktivovaly (`cannot import name 'genai' from 'google'`). Po opravě je nutné funkce v Administraci → Funkce znovu zapnout.

## [0.11.3] - 2026-08-31

#### Added

- **Doplněn český překlad (1 nový klíč).** „+{{COUNT}} more" → „+{{COUNT}} dalších". Pokrytí cs-CZ 2217/3122 (71 %).

#### Changed

- **Upstream merge 0.11.3** (11 commitů, 11 souborů — hotfix pár hodin po 0.11.2). **Žádné nové migrace**, schéma DB beze změny, záloha nebyla nutná. Migrační chain ověřen: jeden head `d4c1a8e37b62`, 58 revizí. Merge proběhl **bez jediného konfliktu**.
- Fork patche ověřeny beze změny: Node heap 6144 v `Dockerfile`, iframe embedding (`env.py`, `security_headers.py`), Umami (`config.py`, `main.py`), `$i18n.t()` v kalendáři, `UserMenu.svelte` bez „Admin Settings", vlastní favicony, vypnuté upstream CI workflows.

## [0.11.2] - 2026-08-31

#### Added

- **Doplněn český překlad (4 nové klíče).** 3119 → 3122 klíčů (upstream jeden klíč odstranil). Nově: „Režim přístupnosti", „Rodina písma" a nastavení lokálního písma rozhraní, hlášení o částečně neúspěšném nahrání souborů.

#### Changed

- **Upstream merge 0.11.2** (100 commitů, 175 souborů). **Žádné nové migrace** — schéma DB beze změny, zálohu nebylo nutné pořizovat. Migrační chain ověřen: jeden head `d4c1a8e37b62`, 58 revizí.
- Fork patche ověřeny beze změny: Node heap 6144 v `Dockerfile`, iframe embedding (`env.py`, `security_headers.py`), Umami (`config.py`, `main.py`), `$i18n.t()` v kalendáři, odstraněná položka „Admin Settings" v `UserMenu.svelte`, vlastní favicony, vypnuté upstream CI workflows.

## [0.11.1] - 2026-08-25

#### Added

- **Doplněn český překlad (111 nových klíčů).** 3024 → 3119 klíčů; pokrytí cs-CZ 2214/3119 (71 %). Nové oblasti: oprávnění nástrojů (Povolit/Zamítnout volání), správa lokálních modelů (LM Studio, stahování/načítání), terminál a sandbox iframe, Tika 3.x/4.x, přeindexování vektorů, výchozí nastavení rozhraní.

#### Changed

- **Upstream merge 0.11.1** (462 commitů). 3 nové migrace (`1ce6ade7d93b` index group_member.user_id, `6d09d1bf1f23` oprava dvojitě zakódovaného user OAuth, `d4c1a8e37b62` chat timer_at + indexy) — DB záloha pořízena před nasazením. Migrační chain ověřen: jeden head `d4c1a8e37b62`, 58 revizí.
- **Přihlašovací stránka převzata z upstreamu.** Fork měl vlastní (centrované) umístění loga; upstream k němu ve v0.11.1 doplnil licenční doložku, že se jeho sign-in logo nesmí měnit ani přesouvat. Kosmetická fork úprava proto zrušena a použita upstream verze.

#### Fixed

- **Anglické názvy měsíců a dnů v kalendáři.** Upstream znovu odstranil `$i18n.t()` u `miniMonthNames` (`CalendarSidebar.svelte`) a nově i u `DAY_NAMES` (`CalendarView.svelte`). Obojí vráceno, upstream velikosti písma (`0.6875rem`) zachovány.

## [0.11.0] - 2026-07-27

#### Added

- **Doplněn český překlad (611 nových klíčů).** v0.11.0 přineslo 611 nových i18n klíčů (2578 → 3024). Všechny byly přeloženy do češtiny — popisky admin nastavení, oprávnění, sub-agenti, proměnné konverzace, zhuštění kontextu, LDAP/OAuth, extrakce dokumentů, plurály (`_one/_few/_many/_other`). Pokrytí cs-CZ: 2112/3024 (69,8 %); zbylé prázdné klíče byly nepřeložené už před tímto vydáním. Terminologie sjednocena s forkem (Prompt → Instrukce, Chat → Konverzace, Workspace → Tvorba Agentů).

#### Changed

- **Upstream merge 0.11.0.** 616 commitů, kompletní redesign UI. **7 nových schema migrací** (chat message meta, user variables, chat variables, automation folder, current_message_id, memory covering index, unique normalized email) — DB záloha pořízena před nasazením.
- **`SecurityHeadersMiddleware` přepsán upstreamem na pure ASGI**; fork patch pro iframe embedding znovu aplikován (odstranění `X-Frame-Options` se nyní vyhodnocuje jednou v `__init__` jako `_strip_xframe`, konzistentně s cachovanými hlavičkami).

#### Fixed

- **Anglické názvy měsíců v mini kalendáři.** Upstream v0.11.0 odstranil `$i18n.t()` u `miniMonthNames` v `CalendarSidebar.svelte` (v0.10.2 ho ještě měl) bez náhrady — v českém UI by se měsíce zobrazovaly anglicky. Wrapper vrácen, upstream styl (`font-normal`) zachován.

## [0.10.2] - 2026-07-01

#### Changed

- **Upstream merge 0.10.2.** Pulled latest upstream into the Airis Chat 3.0 fork on 2026-07-01. Clean auto-merge, no conflicts. Contains a bugfix to the existing `b10670c03dd5` user-table migration (JSON conversion) — already applied on prod during the v0.10.1 deploy, so no new schema migration runs on the production DB. Fork-specific patches preserved (verified): WEBUI_NAME branding, iframe embedding cookies, Umami SPA tracker, idempotent `last_read_at` migration, Czech translations, `/backups/` gitignore.

## [0.10.1] - 2026-06-29

#### Changed

- **Upstream merge 0.10.0 + 0.10.1.** Pulled latest upstream into the Airis Chat 3.0 fork on 2026-06-29. Major release (352 commits): config reshaped to per-key DB rows (`3ff2c63645b8`), memory path/meta/type additions, chat-message context summary, valve encryption (`ENABLE_VALVE_ENCRYPTION`). Several schema migrations — DB backup taken before deploy. Fork-specific patches preserved: WEBUI_NAME branding, iframe embedding cookies (env.py), Umami SPA tracker (re-applied to the refactored main.py `/api/config`), idempotent `last_read_at` migration, Czech translations.

## [0.9.6] - 2026-06-01

#### Changed

- **Upstream merge 0.9.6.** Pulled latest upstream into the Airis Chat 3.0 fork on 2026-06-02. Massive upstream refactor (peewee migration layer deprecated, legacy table primary keys fixed, knowledge base directories, channels streaming agent, `ConfigVar` rename). Many DB migrations including legacy PK additions — DB backup taken before deploy. Fork-specific patches preserved: WEBUI_NAME branding, iframe embedding cookies (env.py), Umami SPA tracker, idempotent `last_read_at` migration, Czech translations.

## [0.9.5] - 2026-05-09

#### Changed

- **Upstream merge 0.9.5.** Pulled latest upstream into the Airis Chat 3.0 fork on 2026-05-11. Includes security hardening (redirect-based SSRF protection, mass-assignment fixes, public-sharing permission gating) and the new `IFRAME_CSP` env var. No new schema migrations. Fork-specific patches preserved: WEBUI_NAME branding, iframe embedding cookies, Umami SPA tracker, idempotent `last_read_at` migration, Czech translations.

## [0.9.4] - 2026-05-09

#### Changed

- **Upstream merge 0.9.3 + 0.9.4.** Pulled latest upstream releases into the Airis Chat 3.0 fork. Includes new schema migrations (pinned notes per user, memory user_id index) — DB backup taken before deploy. Fork-specific patches preserved: Czech translations, `WEBUI_NAME` branding, iframe embedding (auto `SameSite=None` + `Secure` cookies), Umami SPA tracker fix, idempotent `last_read_at` migration, Railway nightly redeploy workflow.

## [0.9.2] - 2026-04-24

#### Changed

- **Upstream:** Merged `open-webui/main` (0.9.x): scheduled automations, calendar workspace, task list in chat, async backend paths, DB migrations. Git tag `v0.9.2`. **Before deploying:** back up the database / `backend/data` volume (see `BACKUP_DATA.md`).

## [0.9.1] - 2026-04-21

#### Added

- **Railway nightly redeploy (GitHub Actions).** Scheduled workflow (`0 2 * * *` UTC) and manual dispatch to soft-restart the app on Railway via `railway redeploy`, plus optional `railway status --json` debug listing for service name/ID verification.

#### Changed

- **CI:** Railway `redeploy` uses current `@railway/cli` syntax (`--service` and `--yes` only); `RAILWAY_ENVIRONMENT` is passed as an environment variable instead of the unsupported `--environment` flag.
- **Fork branding:** When `WEBUI_NAME` is set, the UI no longer appends “(Open WebUI)” to the custom name.

#### Fixed

- **Umami analytics:** Load the tracker script so `document.currentScript` works correctly in the SPA.
