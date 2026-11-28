# LAB 05 – GitHub Actions: průběh

Repo: https://github.com/pitakjan/SDE_Lab5 · Actions: https://github.com/pitakjan/SDE_Lab5/actions

## 0. Příprava (setup.pdf, kap. 6)
- Lokální repo v `SDE_Lab5/`, remote `origin` → `pitakjan/SDE_Lab5`, branch `main`.
- Zkopírovány soubory labu, `.env.example` → `.env` (`DATA_PATH="json/data.json"`); `.env` je v `.gitignore`, na GitHub nejde.
- Commit „Uploaded lab files“ + push.
- **Nové:** každý push hned spustil workflow `Python application` (trigger `on: push`). Byl zelený, i když v něm byl jen `run: python3` bez skriptu – exit 0 ≠ „něco se otestovalo“.

## 1. Teorie + self-assessment (web sdegroup5.github.io)
- Jen kvíz, nic se neodevzdává. Odpovědi jsou ve slidech 16–17 (MC: B, C, C, B; gaps: `needs`, `uses`/`run`, `0`, `.github/workflows`).
- **Nové:** Event → Workflow (YAML v `.github/workflows/`) → Job (vlastní čistý runner, paralelně, pořadí přes `needs:`) → Step (`uses:` = hotová action, `run:` = shell). Step s exit ≠ 0 zastaví job.
- `@v7` = poslední v7.x (doporučeno), `@v7.1.2` = přesně pinnuto.

## 2a. Lokální testy (slide 37–38)
- `python -m venv .venv`, `pip install -r requirements.txt` (pytest, pytest-cov, python-dotenv).
- `python -m pytest test/test.py --cov=src/controller --cov=src/server --cov=src/service` → 3 passed, coverage 96 %.
- Rozbitý `json/data.json` → `test_server_get_successful` FAILED; `.github/scripts/execute_tests.py` vrací exit 1.
- **Nové:** `execute_tests.py` kombinuje výsledek testů **a** práh coverage (80 %) do jednoho exit kódu – to je to, co pak vyhodnocuje Actions.

## 2b. Cvičení – testy v GitHub Actions (slide 43–44)
- `.github/workflows/python-app.yml`: `run: python3 .github/scripts/execute_tests.py`, commit „Modified testing workflow“ → **zelený** běh.
- Push nevalidního `data.json` („Test: invalid JSON“) → **červený** běh (failure); „Restore valid JSON“ → opět zelený.
- **Nové:** CI = stejné kroky jako lokálně (checkout → setup-python 3.14 → pip install → skript), ale na čistém Ubuntu runneru při každém pushi. Runner je prázdný – bez `actions/checkout` by neexistoval žádný soubor. Commit v historii na GitHubu dostane ✔/✘.

## 3a. Cvičení – build binárky (slide 47–58)
- `.github/workflows/build-binary.yml`: `branches: [your-branch]` → `branches: [main]`, commit „Start the build“.
- Push teď spouští **2 workflow paralelně** (test + build), oba zelené; build ~2 min.
- Výsledek: artefakt `app-linux-amd64` (~7,4 MB) u běhu „Build Linux binary“, platnost 90 dní.
- **Nové:**
  - Dokud `branches` neodpovídá, workflow se prostě nespustí – žádná chyba.
  - Multi-stage `Dockerfile.build`: stage `builder` (Python + Nuitka → onefile binárka), stage `app-only` `FROM scratch` = jen ten jeden soubor.
  - `docker build --target app-only --output type=local,dest=dist` → Docker jako build prostředí, výstup je **soubor**, ne image.
  - `actions/upload-artifact` (`archive: false`, `if-no-files-found: error`) – co se neuploaduje, zanikne s runnerem.
  - Binárka běží jen na Linux amd64 (≥ Debian 12) a potřebuje `json/data.json` vedle sebe.

## 3b. Cvičení – Docker image do GHCR přes Release (slide 59–72)
- Release `v1.0.0` publikován v UI (draft by workflow nespustil) → workflow `Docker Image` (event `release`) **zelený**.
- Image: `ghcr.io/pitakjan/sde_lab5/app` s tagy `v1.0.0`, `latest` a plný commit SHA – všechny 3 mají stejný digest.
  - Pozn.: slidy píšou `1.0.0`/short SHA, ve skutečnosti workflow bere `GITHUB_REF_NAME` = `v1.0.0` a `github.sha` = plný SHA.
- Balíček je **veřejný** (zdědil viditelnost z public repa) → `docker pull` bez `docker login`.
- `compose.yml`: `image: ghcr.io/pitakjan/sde_lab5/app:v1.0.0`; `.env` z `.env.example`; `docker compose up -d`.
- `curl -i http://localhost:5000/json/getData` → `HTTP/1.0 200 OK`, `{"data": "{\"characters\": [...]}"}` (první request může přijít moc brzy – onefile binárka se chvíli rozbaluje).
- **Nové:**
  - Trigger `on: release: types: [published]` – běží jen na publikovaný release, ne na push.
  - `permissions: packages: write` + `secrets.GITHUB_TOKEN` (generuje GitHub pro každý běh) → push do GHCR bez osobního tokenu.
  - Dva buildy: #1 `Dockerfile.build` → lokální výstup `./app-only-context`; #2 `Dockerfile.app` s `build-contexts: app-only=...` → tenký `debian:bookworm-slim` image jen s binárkou → push.
  - Název repa se lowercasuje (`SDE_Lab5` → `sde_lab5`), GHCR velká písmena nebere.
  - `data.json` je do kontejneru namountovaný jako volume → změna dat nevyžaduje nový image.

## 4. Final assignment – ZBÝVÁ (neprovedeno)
1. `json/data.json`: nahradit `"NAME"`, `"SURNAME"` vlastním jménem a příjmením.
2. `compose.yml` už ukazuje na vlastní image (hotovo v 3b).
3. `docker compose up` → v prohlížeči `localhost:5000/json/getData`.
4. Screenshoty: (1) `compose.yml`, (2) odpověď v prohlížeči.
