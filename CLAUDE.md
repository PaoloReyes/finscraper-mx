# CLAUDE.md — finscraper-mx

Auto-loaded orientation for agents (and humans). Read this first; you shouldn't need to read the whole repo.

## What this is

A small Python library of **read-only balance scrapers** for Mexican financial institutions. Each
institution is a **provider**; all providers are used the **same way** and return the same `Balance` shape.

## The one interface (do not diverge)

```python
from finscraper_mx import get_provider

provider = get_provider("bitso")(api_key="…", api_secret="…")   # build with the institution's auth fields
balances = provider.fetch_balances()                            # -> list[Balance]
```

A provider is a `core.Provider` subclass with `id` (matches the registry key), `name`, `auth_fields`
(tuple), and `fetch_balances() -> list[Balance]`. Reads always go through `fetch_balances()`; never add
provider-specific public read methods or direct-import usage. Credentials are obtained out of band (a
capture, or the `capture-credentials` skill), never through the provider.

## Architecture

```mermaid
flowchart TD
  caller["caller / finscraper-mx CLI"] -->|"get_provider(id)(**auth)"| reg["institutions registry<br/>PROVIDERS"]
  reg --> bitso["Bitso<br/>auth: api_key + api_secret"]
  reg --> didi["DiDi Cuenta<br/>auth: token + signed_query + wsgsig<br/>captured signed request, replayed verbatim"]
  reg --> gbm["GBM<br/>auth: username + password + totp_secret + device_id<br/>headless login, generates its own TOTP"]
  reg --> klar["Klar México<br/>auth: private_key_pem + device_id + username + password<br/>device key captured from paired phone; per-request RSA MFA"]
  reg --> mp["Mercado Pago<br/>auth: token + session_id + device_id<br/>captured from the signed-in app"]
  reg --> mifel["Banco Mifel<br/>auth: username + password<br/>Keycloak password grant"]
  reg --> ob["Openbank México<br/>auth: username + password + device_uuid<br/>Keycloak-style login + gp-exp global position"]
  reg --> plata["Plata<br/>auth: auth_request + installation_id<br/>capture Auth call from proxy; replayed to mint a session token"]
  reg --> skandia["Skandia México<br/>auth: username + password<br/>mobile app API"]
  bitso -->|"httpx"| bapi[("api.bitso.com · Base RPC (vaults)")]
  didi -->|"httpx"| dapi[("wallet.didipay.com/sofipo")]
  gbm -->|"httpx"| gapi[("auth.gbm.com · appgbm · homebroker")]
  klar -->|"httpx + cryptography"| kapi[("api.klar.mx (Keycloak login + MFA-gated reads)")]
  mp -->|"httpx"| mapi[("mobile.mercadopago.com/mp-home-hub/home")]
  mifel -->|"curl-cffi (login) + httpx"| mifapi[("sso.mifel.net · integracion.mifel.com.mx")]
  ob -->|"httpx"| oapi[("api.openbank.mx (login + mb-api-gp-exp global position)")]
  plata -->|"httpx (HTTP/2 gRPC)"| papi[("prime.platacard.mx")]
  skandia -->|"httpx"| sapi[("mobile.skandia.com.mx")]
  bitso -->|"fetch_balances()"| bal["list of Balance<br/>valued in MXN"]
  didi -->|"fetch_balances()"| bal
  gbm -->|"fetch_balances()"| bal
  klar -->|"fetch_balances()"| bal
  mp -->|"fetch_balances()"| bal
  mifel -->|"fetch_balances()"| bal
  ob -->|"fetch_balances()"| bal
  plata -->|"fetch_balances()"| bal
  skandia -->|"fetch_balances()"| bal
```

| id | auth fields | how the auth is obtained | reads (MXN) |
|----|-------------|--------------------------|-------------|
| `bitso` | `api_key`, `api_secret` | official API key (read-only) | per coin + Bóvedas (on-chain) |
| `didi` | `token`, `signed_query`, `wsgsig` (+ `secdd_*`, `oid`, `rid`) | **mitmproxy capture** of one signed app request, replayed verbatim | Saldo, Mis Ahorros |
| `gbm` | `username`, `password`, `totp_secret`, `device_id` | headless login; generates its own MFA code from `totp_secret` (seed activated once via a Claude-assisted TOTP takeover; `device_id` from a capture) | per strategy |
| `klar` | `private_key_pem`, `device_id`, `username`, `password` | mitmproxy Remote Config flag → hidden dev menu shows the device key (Klar pins its hosts) + your login | Cuenta, Ahorro, Depósito en garantía |
| `mercado_pago` | `token`, `session_id`, `device_id` | **mitmproxy capture** of the app session | Saldo, Apartados, Cripto |
| `mifel` | `username`, `password` | your login (Keycloak password grant) | accounts + Caja |
| `openbank` | `username`, `password`, `device_uuid` | your login + `device_uuid` from a **mitmproxy capture** (Android, patched APK) | checking, savings, investment |
| `plata` | `auth_request`, `installation_id` | **mitmproxy capture** of the app's Auth call | Cuenta, pockets, Acciones, Empresa accounts |
| `skandia` | `username`, `password` | your login (CURP + PIN) | Fondo de Ahorro |

Detailed per-provider call flows: [`docs/flows/bitso.md`](docs/flows/bitso.md) ·
[`docs/flows/didi.md`](docs/flows/didi.md) ·
[`docs/flows/gbm.md`](docs/flows/gbm.md) ·
[`docs/flows/klar.md`](docs/flows/klar.md) ·
[`docs/flows/mercado_pago.md`](docs/flows/mercado_pago.md) ·
[`docs/flows/mifel.md`](docs/flows/mifel.md) ·
[`docs/flows/openbank.md`](docs/flows/openbank.md) ·
[`docs/flows/plata.md`](docs/flows/plata.md) ·
[`docs/flows/skandia.md`](docs/flows/skandia.md) (one `docs/flows/<id>.md` per provider).

How a user obtains each provider's auth fields (what to capture, example `auth_<id>.json`, lifetime):
[`docs/credentials.md`](docs/credentials.md), including the mitmproxy walkthrough most of them need. Edenred is **not** a provider yet (blocked on certificate pinning).

## Rules

Full list in [`.claude/rules/providers.md`](.claude/rules/providers.md). In short:

- **Standard interface only** — `get_provider(id)(**auth).fetch_balances()`; no bespoke public read methods.
- **Stateless** — the library never persists credentials or sessions; the caller passes auth in (non-secret
  cache state, like Mercado Pago's settled-today date, is allowed).
- **No secrets in the repo** — account ids, tokens and passwords live only in local gitignored files
  (`auth_<id>.json`, `*_auth.json`, `*_config.json`, `*_tokens.json`, `*_values.json`, `.env`, `.har`). A fixed public app id
  (e.g. GBM's `CLIENT_ID`) is fine; nothing personal is hardcoded.
- **Runtime dependencies declared in `pyproject.toml`** (`httpx[http2]`, `curl-cffi` for Mifel, `cryptography` for Klar). **Money is `Decimal`**, never float.

## Layout

```
src/finscraper_mx/
  core.py                   Provider, Balance, AccountKind, errors
  institutions/__init__.py  PROVIDERS registry {id: (module, class)} + get_provider()
  institutions/<id>.py      one provider per institution (bitso, gbm, …)
  cli.py                    finscraper-mx list / balances <id> --auth auth_<id>.json
tests/test_<id>.py          one test file per provider (mocked httpx, fake data)
docs/flows/<id>.md          detailed mermaid call-flow per provider
docs/credentials.md         how to obtain every provider's auth fields (incl. mitmproxy capture)
.claude/                    rules · skills · commands · agents · hooks · settings.json
```

## .claude/ structure

- **`rules/`** — repo conventions (`providers.md`).
- **`skills/`** — `scaffold-provider` (scaffold a provider, with templates); `capture-credentials` (find a provider's auth
  fields in the user's mitmproxy dump, safely; what to look for is in `docs/credentials.md`).
- **`commands/`** — `/add-provider <institution>` (runs the provider-builder agent, which follows the skill).
- **`hooks/precommit_gate.py`** — one file: the hook that blocks commit/push, and `--check` for a manual gate run.
- **`agents/`** — `provider-builder` (subagent that adds/maintains providers end to end).
- **`settings.json`** — permissions for the dev commands + the pre-commit hook.

## Prerequisites

- Python 3.12 or newer.

**Agents:** check `python3 --version` before running tests or the gate.

## Workflows

- **Get credentials from a capture** → the `capture-credentials` skill ([`docs/credentials.md`](docs/credentials.md#capturing-app-traffic-with-mitmproxy)).
- **Add a provider** → `/add-provider <institution>`, the `scaffold-provider` skill, or hand it to the `provider-builder` agent.
- **Before commit/push** → the hook runs the gate automatically; run it by hand with:
  ```bash
  .venv/bin/python .claude/hooks/precommit_gate.py --check
  ```
  It checks provider compliance, per-provider tests, README + architecture diagram + flow docs + credential
  guide in sync,
  no tracked secrets, and a green suite.
- **Dev setup:** `python -m venv .venv && .venv/bin/pip install -e ".[dev]" && .venv/bin/pytest`
