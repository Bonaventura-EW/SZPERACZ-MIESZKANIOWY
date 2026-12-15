# Changelog — SZPERACZ MIESZKANIOWY

Format: [Keep a Changelog](https://keepachangelog.com/pl/1.0.0/)

## [Unreleased]

### 🐛 Fix: Drugi scan tego samego dnia z mniejszą liczbą ogłoszeń nie gubi już flow
- `scraper.py::generate_dashboard_json()`: aktualizacja istniejącego wpisu `daily_counts` dla dzisiejszej daty była warunkowa (`result["count"] >= today_entry["count"]`) — drugi scan tego samego dnia z mniejszą liczbą ogłoszeń niż pierwszy (normalna fluktuacja OLX przy opóźnionym cronie/backup scanie, nie błąd) po cichu pomijał całą aktualizację (`count`, `median_price`, `promoted_count`, `price_distribution`, `added`/`removed`) — jego flow przepadał bezpowrotnie, bo wpis dnia już istniał.
- Ochronę przed prawdziwym scanem błędnym/częściowym zapewnia już osobna flaga `is_scraper_error`/`skip_daily_update` wcześniej w funkcji — porównanie liczb w bloku `daily_counts` było redundantne. Usunięte: wpis dnia = stan ostatniego scanu, `added`/`removed` nadal sumowane (nie nadpisywane) między scanami tego samego dnia.
- Propagacja z repo-brata `Bonaventura-EW/SZPERACZ` (manifest `2026-12-12-same-day-rescan-update`, issue #9).

### 📊 Feature: Histogram cen — stała siatka kubełków w danych, próg i oś w prezentacji
- `scraper.py::build_price_distribution()` liczyła dynamiczny, „ładny" krok (~14 kubełków między min i max ceną *dnia*, zaokrąglony do {1,2,2.5,5,10}×10^n). Pojedyncza droga oferta rozciągała zakres, a różne dni miały różną siatkę kubełków — suwak dnia na histogramie „💰 ROZKŁAD CEN" (`docs/index.html`) przestawiał oś przy każdym przeciągnięciu.
- Nowy `PRICE_DIST_STEP = 100` (zł) — zamiast dynamicznego kroku, scraper zapisuje teraz WYŁĄCZNIE niepuste kubełki `[from, from+100)` na siatce wyrównanej do zera, bez progu i bez dopełniania zer. Pełny zakres cen zostaje w danych, więc próg/krok prezentacji można zmienić bez przeliczania historii.
- `docs/index.html`: próg prezentacji `HIST_MAX_PRICE = 5000` zł (oferty droższe pokazywane jako zbiorczy kafelek „Pow. 5000 zł", nie na wykresie) i wspólna oś histogramu liczona ze wszystkich dni profilu (`computeHistAxis()`) — słupki mają teraz tę samą siatkę niezależnie od dnia. Zachowana zgodność z wpisami sprzed migracji (dynamiczny krok, `histOnGrid()`/`histBarsForEntry()`), gdyby historia gita była kiedyś odtwarzana od zera.
- Wartości `PRICE_DIST_STEP=100`/`HIST_MAX_PRICE=5000` wyznaczone z realnego rozkładu cen mieszkań w Lublinie (87% cen podzielnych przez 100, próg obejmuje ~99% aktywnych ofert, 11/645 ofert ponad niego) — NIE skopiowane 1:1 z repo-brata (tam rynek pokoi, krok 25 zł/próg 1500 zł).
- Jednorazowy `rebuild_price_distribution.py` przeliczył 90 historycznych wpisów `daily_counts[].price_distribution` z migawek `data/dashboard_data.json` w historii gita, weryfikując że stary algorytm na cenach z migawki odtwarza zapisany rozkład 1:1 przed podstawieniem nowego.
- Propagacja z repo-brata `Bonaventura-EW/SZPERACZ` (manifest `2026-11-03-price-histogram-fixed-step`, issue #7).

### 🛡️ Guard: Odróżnienie awarii pobrania strony paginacji od końca wyników
- `scraper.py::scrape_profile()`: pętla paginacji miała trzy różne warunki `break` (błąd transportu po wyczerpaniu retry w `_http_get`, pusta strona, duplikat ID poprzedniej strony) i wszystkie były nierozróżnialne na wyjściu — funkcja zwracała ten sam `count` bez żadnej flagi. Awaria transportowa w środku paginacji cicho oddawała częściowy wynik, który mógł zmieścić się pod progiem `SANITY_MAX_DROP_RATIO=0.40` i zostać zaksięgowany jako poprawny scan (fałszywa archiwizacja/dołek w trendzie).
- Wyjście przez `except NETWORK_ERRORS` ustawia teraz `incomplete=True` + `incomplete_reason` w wyniku `scrape_profile()`. Legalne końce (pusta strona, duplikat ID) tego nie ustawiają.
- `_check_sanity()` traktuje `incomplete=True` jako zawsze-błąd (jak `count=0`), niezależnie od progów procentowych — wpina się w istniejącą bramkę cooldown+retry → `anomaly_detected`, więc `generate_dashboard_json()` nie nadpisuje stanu bez dodatkowej ścieżki kodu.
- Propagacja z repo-brata `Bonaventura-EW/SZPERACZ` (manifest `2026-09-12-pagination-abort-guard`, issue #4). Wdrożone jako natywne rozszerzenie naszego stosu `requests`/`curl_cffi` (brat używa Playwrighta — nie kopiowaliśmy jego implementacji), i jako rozszerzenie istniejącej bramki anomalii zamiast nowego statusu/alertu.

### 🛡️ Guard: Retry (429/5xx) + rotacja profilu impersonacji TLS przy 403
- `scraper.py`: warstwa `curl_cffi` (preferowana ścieżka HTTP) nie miała **żadnego** ponawiania — tylko fallback `requests` miał `Retry`/`HTTPAdapter`. Jeśli OLX/CloudFront zablokowałby akurat odcisk `impersonate="chrome"` (dokładnie taka awaria dotknęła repo-brata: 403 na każdy request jednego profilu, 200 na inny), zostawaliśmy bez fallbacku, a 403 był połykany cicho jako pusta strona.
- Nowy `IMPERSONATE_PROFILES = [IMPERSONATE_TARGET, "safari", "firefox", "edge"]` (stabilne aliasy zamiast nazw wersjonowanych, które znikają między wydaniami `curl_cffi`) + `_available_impersonate_profiles()` filtruje listę do profili wspieranych przez zainstalowaną wersję biblioteki.
- Nowy helper `_http_get()` w `scrape_profile()`: ponawia **429/5xx** i błędy transportu z backoffem wykładniczym (`HTTP_MAX_RETRIES=3`, `HTTP_BACKOFF_BASE=2`), a przy **403** ROTUJE profil impersonacji (buduje sesję kolejnym profilem — ponawianie tym samym odciskiem TLS nie ma sensu). Statusy 4xx inne niż 403 (404/410) przechodzą bez ponawiania. Gdy padną wszystkie profile/próby — podnosi wyjątek HTTP (403 przestaje być cichy) i istniejący sanity check łapie anomalię jak dotąd.
- `get_session(impersonate=None)` przyjmuje teraz opcjonalny profil (domyślnie `IMPERSONATE_TARGET` — zachowanie wsteczne).
- Propagacja z repo-brata `Bonaventura-EW/SZPERACZ` (manifest `2026-08-24-olx-tls-impersonation`, issue #2). Wdrożone w okrojonej formie: bez skryptu diagnostycznego i workflowu (`never_touch: .github/workflows/**`) oraz bez alertu `profile_empty` (redundantny z `SANITY_MIN_COUNT`). Bez nowych zależności.

## [1.7.0] — 2026-08-12

### 📊 Feature: Banner błędu na dashboardzie (czyta scan_status.json)
- Dashboard (`docs/index.html`) dotąd ładował wyłącznie `dashboard_data.json`, więc gdy scan był odrzucony przez sanity check (`anomaly_detected`), użytkownik nie widział żadnego komunikatu — dane wyglądały na aktualne, mimo że pochodziły z ostatniego udanego scanu.
- Dodano baner ostrzegawczy: `loadScanStatus()` pobiera `data/scan_status.json` (endpoint API) i przy statusie `anomaly_detected` / `error` pokazuje czerwony baner „Ostatni scan (…) odrzucony — dane mogą być nieaktualne" wraz z powodem (`error` lub `anomaly_reasons`). Status `partial_anomaly` = baner bursztynowy (ostrzeżenie). Przy `success` baner jest ukryty.
- Zero nowych zależności (czysty fetch + DOM), spójne z resztą dashboardu.

### 🛡️ Guard: Impersonacja TLS (curl_cffi) — obejście blokad WAF po fingerprincie JA3
- Scany #115–#117 (2026-08-12) zwracały `count=0` w ~0,3 s i były odrzucane przez sanity check (`anomaly_detected`) — klasyczny objaw blokady OLX. Nagłówki HTTP były poprawne, więc najprawdopodobniejsza przyczyna to blokada po **fingerprincie TLS/JA3** pythonowego `requests`.
- `scraper.py`: `get_session()` używa teraz **`curl_cffi`** z `impersonate="chrome"`, podszywając się pod TLS prawdziwego Chrome'a. `requests` pozostaje jako automatyczny fallback (gdy `curl_cffi` niedostępny — `_HAS_CURL_CFFI`). Przy impersonacji NIE nadpisujemy `User-Agent` (impersonate dostarcza spójny UA + nagłówki `sec-*` pasujące do TLS; obcy UA rozjechałby fingerprint).
- Wspólny zestaw wyjątków `NETWORK_ERRORS` obsługuje oba backendy; log `[SCAN]` pokazuje aktywny backend HTTP (weryfikacja w logach Actions).
- `requirements.txt`: dodano `curl_cffi>=0.7.0` (precompiled wheels — instaluje się w Actions bez zależności systemowych).
- Sanity checks pozostają siatką bezpieczeństwa: jeśli impersonacja nie pomoże, dane nadal nie zostaną nadpisane. Skuteczność do zweryfikowania na kolejnym scanie w GitHub Actions (blokada mogła być też IP-based / JS-challenge — wtedy potrzebne proxy residential lub headless Chromium).

## [1.6.3] — 2026-08-03

### 🛡️ Guard: Archiwum ofert zachowywane w całości i ciągle (bez cap 500)
- `scraper.py` przycinał `archived_listings` do ostatnich 500 wpisów (`if len(...) > 500: [-500:]`), przez co najstarsze zniknięcia ofert były bezpowrotnie usuwane. Efekt: historia „Odpływ ofert" (`docs/trend.html`) sięgała tylko ~14 dni wstecz, mimo że trend liczy 90 dni. Lista dobiła do ~479/500, więc cap zaczynał aktywnie kasować dane.
- Usunięto przycinanie — archiwum rośnie teraz w pełni i zachowuje kompletną historię zniknięć ofert z rynku. Od kolejnych scanów historia odpływu narasta bez końca, a zakresy 1M/3M/… na wykresie odblokowują się w miarę jej wzrostu.
- Uwaga: wpisy usunięte przez wcześniejszy cap (sprzed ~2026-07-18) są nie do odzyskania — zmiana zapobiega dalszej utracie, nie odtwarza przeszłości.

## [1.6.2] — 2026-08-03

### 🐛 Fix: Zbyt ostre blokowanie zakresu 3M na wykresie trendu
- Próg blokowania z 1.6.1 (`spanDays <= d`) wyłączał zakres 3M mimo ~3 miesięcy danych (historia trendu = 90 dni, dokładnie równe oknu 3M), więc działał tylko 1M.
- `docs/trend.html`: zmiana progu na ostry (`spanDays < d`) — preset jest blokowany dopiero, gdy dane NIE sięgają tak daleko wstecz. Efekt: wykres trendu (90 dni) ma aktywne **1M i 3M** (6M/1R wyszarzone); wykres „Odpływ ofert" (dane z `archived_listings` sięgają tylko 2026-07-18, ~14 dni) ma nadal wyłączone presety poza „Całość". Zakresy odblokowują się wraz z narastaniem historii.

## [1.6.1] — 2026-08-03

### 🐛 Fix: Przyciski zakresu na wykresie „Odpływ ofert" wyglądały na zepsute
- Zakresy 1M/3M/6M/1R przełączały klasę `active`, ale wykresu nie zmieniały, bo dane o odpływie mają dopiero ~14 dni (archiwizacja z datą od 2026-07-20) — każdy preset szerszy niż historia pokazywał to samo co „Całość". To samo dotyczyło 6M/1R na wykresie głównym (90 dni historii).
- `docs/trend.html`: nowa funkcja `updateRangeAvailability(groupId, spanDays)` blokuje (`disabled` + wyszarzenie, `title="Za mało danych w tym zakresie"`) presety szersze niż dostępny przedział danych, osobno dla każdego wykresu. Jeśli aktywny zakres stanie się niedostępny (np. po zmianie profilu), widok wraca do „Całość". Zakresy odblokowują się automatycznie wraz z narastaniem historii.

## [1.6.0] — 2026-08-03

### 📊 Feature: Nowa strona „Trend w czasie" (docs/trend.html)
- Wzorowana na bliźniaczym projekcie SZPERACZ (`trend.html`), dostosowana do danych i kolorystyki tego projektu (akcent złoty `#FFD700`, spójny z `docs/index.html`).
- Dwa interaktywne wykresy na czystym Canvas (zero zewnętrznych zależności):
  - **Trend w czasie** — liczba aktywnych ofert w czasie (linia + gradient), znaczniki MAX/MIN/wartość bieżąca, statystyki zmiany 1D/1M/6M/1R, przełączniki zakresu 1M/3M/6M/1R/Całość, przeciąganie po wykresie = przybliżenie (drag-to-zoom) + „Reset", hover z celownikiem i tooltipem.
  - **📉 Odpływ ofert** — dzienna liczba ogłoszeń znikających z rynku + wygładzona średnia 7-dniowa; statystyki Śr./dzień, Rekord, Suma w oknie.
- Źródło danych: `data/dashboard_data.json` (GitHub Raw, cache-bust `?t=`). Linia trendu z `daily_counts[].{date,count}`; odpływ liczony z `archived_listings[].archived_date` (dzień archiwizacji). Obsługa wielu profili przez selektor (`is_category` → sort/prefix), gotowa na przyszłe źródła.
- `docs/index.html`: dodany przycisk „Trend" w topbarze (klasa `.btn-trend`) prowadzący do `trend.html`; strona trendu ma przycisk powrotu „Dashboard".

## [1.5.3] — 2026-06-16

### 🛡️ Guard: Wykrywanie niepełnego scanu (masowy „missing") + ekspozycja w API
- Scan #55 (15.06) zwrócił 429 zamiast ~585 ofert — niepełny scrape OLX, w którym **217 ofert (36.6% bazy) zniknęło w jednym scanie**. Spadek total wyniósł tylko 27%, więc **nie** przekroczył progu anomalii (`SANITY_MAX_DROP_RATIO = 0.40`) i scan przeszedł jako `success`. Realne ryzyko: przy drugim niepełnym scanie z rzędu mechanizm 2-scan zarchiwizowałby ~200 ofert naraz.
- Nowy próg `SANITY_MAX_MISSING_RATIO = 0.25` w `scraper.py`: gdy liczba ofert świeżo nieobecnych (`carried_missing`, `missing_count` 0→1) przekracza 25% bazy sprzed scanu, `generate_dashboard_json()` dokleja obiekt `partial_scan_warning` (`missing_this_scan`, `base_count`, `scanned_count`, `missing_ratio`, `message`) do `scan_entry` i flow stats. Dane są nadal zapisywane (znalezione oferty są realne) — to ostrzeżenie, nie odrzucenie.
- `main.py`: nowy status `partial_scan` + pole `warning` (poziom główny) i `partial_scan_warning` (per profil) w `scan_status.json` / `scan_history.json`; opcjonalne pole `warning` w `api.json`. Status `partial_scan` kończy się exit 0 (sukces z ostrzeżeniem), log: `⚠️ … OSTRZEŻENIE (niepełny scan)`.
- Ręczny scan #56 odbudował bazę do 627 ofert — 217 brakujących wróciło (`missing_count` zresetowany), potwierdzając diagnozę niepełnego scrape.
- `API.md`: udokumentowano status `partial_scan`, pola `warning` / `partial_scan_warning` oraz przykład odpowiedzi.

## [1.5.2] — 2026-06-03

### 🛡️ API: Czytelny komunikat gdy scan odrzucony przez mechanizm anomalii
- Gdy sanity check odrzucał scan (`status: anomaly_detected` / `partial_anomaly`), pola `error` i `error_detail` w `scan_status.json` / `scan_history.json` zostawały `null` — w logach GitHub Actions widać było mylące `❌ Scan #N FAILED — None`, a konsument API nie wiedział, czemu scan padł.
- `main.py` ustawia teraz przy anomalii czytelny `error` („Scan odrzucony przez mechanizm anomalii (sanity check) — dane NIE zostały zaktualizowane") oraz `error_detail` z powodami per profil (np. „[mieszkania_lublin] spadek 52.6% vs poprzedni count=604").
- `build_profiles_summary()` propaguje do obiektu profilu pola `anomaly_reasons` (lista powodów) i `previous_good_count` (punkt odniesienia z ostatniego udanego scanu).
- Log końcowy rozróżnia anomalię (`⚠️ Scan #N ANOMALY — …`) od twardego błędu (`❌ … FAILED`).
- `API.md`: udokumentowano statusy `anomaly_detected` / `partial_anomaly`, nowe pola profilu oraz przykład odpowiedzi.

## [1.5.1] — 2026-06-02

### 🐛 Fix: „Znikło" (API + dashboard) liczone z potwierdzonych usunięć
- `flow_removed` w `generate_dashboard_json()` liczył wcześniej KAŻDĄ pojedynczą nieobecność oferty w danym scanie (`old_ids - current_ids_new`), co przy niekompletnych wynikach OLX (mix Otodom) zawyżało wartość do kilkudziesięciu (np. 58, 75) mimo że realnie znikało 1–9 ofert.
- Teraz `flow_removed` liczy wyłącznie oferty **potwierdzone jako usunięte** — te, które przechodzą do `archived_listings` w tym scanie (drugą nieobecność z rzędu, `missing_count >= 2`). To samo kryterium co mechanizm archiwizacji 2-scan.
- Wpływa na: `listings_removed` w `scan_status.json` / `scan_history.json` (kolumna „Znikło" w API) oraz pole `removed` w `daily_counts` (wykres „Przybyło/Zniknęło" i kafelek „Zniknęło" na dashboardzie). `added` bez zmian (nowa oferta jest realnie nowa od razu).

## [1.5.0] — 2026-06-01

### ⏳ Dashboard: Sekcja „Rotacja rynku" — jak szybko oferty schodzą
- Nowa sekcja w panelu szczegółów (pod histogramem cen, nad wykresem trendu) licząca czas życia ofert z `archived_listings` (`first_seen` → `archived_date`).
- Kafelki: **mediana dni na rynku**, **% znika ≤7 dni**, **% wisi ≥30 dni**, średnia dni. Na bieżących danych: mediana 16 dni, 14% ≤7 dni.
- **Histogram czasu życia** (`<3d / 3–7d / 1–2 tyg / 2–4 tyg / >mies.`) z liczbami i % w tooltipie. Próg bezpieczeństwa: <5 ofert archiwalnych → komunikat zamiast wykresu.
- Zweryfikowano runtime w jsdom (render kafelków + histogramu, bez wyjątków).

### 📊 Dashboard: Historia ceny pojedynczej oferty (sparkline + modal)
- Nowa kolumna **📈 Cena** w tabeli ofert — mini-sparkline (SVG) pokazujący trajektorię ceny dla każdej oferty z `price_history`; zielony punkt = spadek, czerwony = wzrost. Oferty bez zmian ceny: „—".
- Klik w sparkline otwiera **modal z wykresem (Chart.js, linia + markery)**: etykiety delt nad punktami (własny inline-plugin, bez dodatkowych zależności), tooltipy (cena + Δ), badge sumaryczny „▼ −X zł (−Y%) od publikacji" i kafelki (start / teraz / liczba zmian / mediana zmiany).
- Reużyto istniejącą infrastrukturę modala (zwolnioną po usunięciu modala scanu). Zweryfikowano runtime w jsdom (render tabeli, otwarcie/zamknięcie modala, plugin delt — bez wyjątków).

### 🛡️ Dashboard: Self-host bibliotek + usunięcie przycisku scanu
- Biblioteki Chart.js, hammer.js i chartjs-plugin-zoom przeniesione z zewnętrznego CDN do `docs/vendor/` — dashboard nie zależy już od cdnjs (wykresy działają nawet gdy CDN padnie). Pliki same-origin, więc SRI zbędne.
- Usunięto przycisk „Scan teraz" wraz z modalem PAT — token GitHub (scope `repo`) nie jest już wpisywany ani przechowywany w `localStorage` przeglądarki (eliminacja ryzyka wycieku). Scan i tak działa automatycznie codziennie (`scan.yml`) + failsafe.

## [1.4.0] — 2026-06-01

### 🛡️ Refactor/Test: Testy jednostkowe + uproszczenie histogramu cen
- `build_price_distribution()` wyciągnięta z `generate_dashboard_json()` na poziom modułu (testowalna).
- Usunięto martwy blok „last price edge case" — dowiedziono, że po pętli `s > mx`, więc dodawał zawsze `0`. Test własnościowy (500 losowych zestawów) potwierdza niezmiennik: suma liczników słupków == liczba ofert z ceną.
- Dodano `tests/test_scraper.py` (17 testów, bez sieci): `parse_price`, `parse_date_text`, `extract_listing_id`, `_check_sanity` (wszystkie 5 zapór), `build_price_distribution`.

### ⚙️ Workflow/Config: Hardening
- Ujednolicono wersję Pythona we wszystkich workflowach na **3.12** (`weekly_report.yml` używał 3.11).
- `scan.yml`: doprecyzowano komentarz cron — `07:00 UTC` = 9:00 latem (CEST) / 8:00 zimą (CET); pominięty scan łapie `failsafe.yml`.
- Rozszerzono `.gitignore` (`.venv`, `.pytest_cache`, `*.pyc`, pliki tymczasowe Excela `~$*.xlsx` itd.).
- `requirements.txt`: komentarz wyjaśniający rolę `brotli` (dekodowanie `br`).

## [1.3.0] — 2026-06-01

### 🛡️ Fix: Zatrzymanie niekontrolowanego wzrostu plików danych (Excel/JSON)
- `update_excel()` przebudowany: arkusz profilu trzyma teraz **pełną serię liczników** (1 wiersz/scan, limit `MAX_SUMMARY_ROWS = 365`) oraz **snapshot bieżących ogłoszeń przebudowywany co scan** zamiast kumulowania ~600 wierszy przy każdym uruchomieniu.
- Arkusz `historia_cen` odbudowywany z `price_history` (JSON = źródło prawdy) — rejestruje wyłącznie realne zmiany ceny, nie powiela wszystkich ofert co scan.
- Skutek: rozmiar Excela spadł z **4,06 MB → 95 KB**; przy symulacji 20 scanów arkusze są stabilne (~634 / 237 wierszy zamiast >12 000).
- `generate_dashboard_json()`: dodano **trymowanie `price_history` do 90 dni** (analogicznie do `daily_counts` i `scan_history`).
- Jednorazowa regeneracja `data/szperacz_mieszkaniowy.xlsx` — odchudzenie istniejącego pliku; `dashboard_data.json` nietknięty.

### 🐛 Fix: Usunięcie martwej struktury `promotion_history` (top-level) — przeciek pamięci
- Pole `pd_["promotion_history"]` na poziomie profilu tworzyło pustą listę dla każdego ID ogłoszenia, ale **nigdy do niej nie zapisywało** (realna historia promocji żyje w `nl["promotion_history"]` per-ogłoszenie). Rosło bez końca (1206 pustych kluczy).
- Usunięto inicjalizację, blok backward-compat i zapis pustych list w `generate_dashboard_json()`. Historia promocji per-ogłoszenie pozostaje nietknięta.
- Migracja danych: wyczyszczono 1206 pustych kluczy z `data/dashboard_data.json` (niepuste klucze byłyby zachowane — żadnych nie było).

### 📝 Docs/Tooling: Spójność wejścia i dokumentacji
- `main.py`: dodano `argparse` z flagą `--scan` (dotąd flaga była po cichu ignorowana). Nieznane argumenty zwracają teraz czytelny błąd, `--help` działa. Wywołanie bez argumentów nadal skanuje (kompatybilność wsteczna z workflow).
- `JAK_DZIALA_SYSTEM.md`: poprawiono nieaktualną nazwę pliku Excela `szperacz_olx.xlsx` → `szperacz_mieszkaniowy.xlsx`.
- `API.md`: dodano sekcję dokumentującą endpoint `data/api.json` (dotąd opisany tylko w `API_INFO.txt`).

## [1.2.0] — 2026-05-29

### ✨ Feature: Nowy uproszczony endpoint API — data/api.json
- Dodano generowanie `data/api.json` po każdym scanie (w `main.py`).
- Plik zawiera: łączną liczbę ogłoszeń (`total_listings`) oraz 3 ostatnie udane scany z datą, liczbą ogłoszeń, przybyłymi i ubyłymi (`added`, `removed`).
- Scany posortowane od najnowszego; pola `added`/`removed` = null przy pierwszym scanie w historii.
- Dane dotyczą profilu `mieszkania_lublin` (Mieszkania na wynajem — Lublin).
- Dodano `API_INFO.txt` z pełną dokumentacją nowego endpointu.

## [1.1.0] — 2026-05-16

### 🐛 Fix: Paginacja ucinała ostatnie strony OLX
- `get_next_page_url()` zatrzymywała się gdy OLX usuwał `pagination-forward` na przedostatnich stronach (mimo że dalsze strony istniały).
- Dodano fallback: parsowanie wszystkich linków `?page=N` w paginacji i wykrywanie maksymalnego dostępnego numeru strony.
- Dodano ochronę przed zapętleniem — jeśli kolejna strona zwraca te same ID co poprzednia, paginacja kończy się.
- Skutek: scan z 16.05.2026 złapał tylko 17/20 stron i zgubił ~120 aktywnych ogłoszeń.

### 🛡️ Fix: Ochrona przed masową fałszywą archiwizacją
- Wprowadzono mechanizm „2 scany potwierdzenia" przed archiwizacją.
- Każde ogłoszenie nieznalezione w scanie zwiększa `missing_count`; archiwizacja następuje dopiero przy `missing_count >= 2` (dwie nieobecności z rzędu).
- Ogłoszenia z `missing_count == 1` pozostają w `current_listings`, gotowe do reaktywacji w następnym scanie.
- Dodano logi `[MISSING 1×]` i `[ARCHIVED]` dla obserwowalności.

### 🔄 Recovery
- Przywrócono 124 ogłoszenia z dnia 2026-05-16 błędnie wrzucone do archiwum.
- Zaktualizowano `daily_counts` i `scan_history` dla tego dnia.

## [1.0.0] — 2026-04-30

### ✨ Feature: Inicjalna implementacja
- Scraping kategorii mieszkań OLX Lublin (`wynajem/lublin/`)
- Crosscheck wyników (porównanie z nagłówkiem strony)
- Zapis danych do `dashboard_data.json` i Excel
- Ochrona danych: brak archiwizacji przy 0 wynikach
- Śledzenie zmian cen, historia archiwalna

### 📊 Chart: Dashboard żółto-niebieski
- Pojedynczy kafelek hero z licznikiem i statystykami
- Wykres słupkowy (7/14/30 dni) z adaptywną skalą Y
- Tabela ogłoszeń z sortowaniem kolumn
- Badge "NOWE" dla ogłoszeń z ostatnich 24h
- Motyw ciemny / jasny

### 📧 Email: Tygodniowy raport
- Podsumowanie profili z tabelą statystyk
- Top-50 ogłoszeń z cenami i zmianami
- Załącznik Excel

### ⚙️ Workflows
- `scan.yml` — codzienny scan o 9:00 CET
- `weekly_report.yml` — raport w poniedziałek 9:30
- `failsafe.yml` — backup scan o 11:00 UTC jeśli brak scanu
