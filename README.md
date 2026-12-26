# TTF Gas Desk | European Gas, Power and Carbon Markets

**Guguloth Sai Poojith** · B.Tech Mechanical Engineering · IIT Madras · Class of 2027

[LinkedIn](https://www.linkedin.com/in/sai-poojith-58901a29a/) · [GitHub](https://github.com/poojithh) · [Email](mailto:me23b106@smail.iitm.ac.in) · [Original dashboard repository](https://github.com/ak16o7/ttf-gas-desk)

[Market brief](#market-brief) · [Dashboard](#dashboard) · [Methodology](#methodology) · [Data sources](#data-sources) · [Setup](#setup)

**How much does a €3/MWh rise in Dutch TTF gas change the cost of producing electricity in Germany?**

Mechanical engineering taught me to start with the energy balance. A gas plant converts only part of its fuel input into electricity, so a change in gas prices can have a larger effect on generation costs than the headline price suggests. I’m interested in when that cost increase reaches the power market and when wind, imports or other generators absorb it.

This portfolio case study uses the open-source **TTF Gas Desk** dashboard. The worked example and market commentary below show how I would interpret its data. The application and data integrations come from the [upstream project](https://github.com/ak16o7/ttf-gas-desk).

## Market brief

### A gas price shock and the German clean spark spread

Suppose a Norwegian supply disruption lifts Dutch Title Transfer Facility (TTF) gas from €30 to €33/MWh. German baseload power rises by €2/MWh for the same delivery period. What happens to the margin of a gas-fired generator?

> **Illustrative scenario** · All prices are hypothetical. Plant efficiency stays at 55% on a gross calorific basis. The EU allowance price stays at €75 per tonne of CO₂.

| Input or result | Before | After | Change |
|---|---:|---:|---:|
| TTF gas, €/MWh of fuel | 30.00 | 33.00 | +3.00 |
| German baseload power, €/MWh of electricity | 90.00 | 92.00 | +2.00 |
| Gas generation cost including carbon, €/MWh of electricity | 79.64 | 85.09 | +5.45 |
| **Clean spark spread, €/MWh of electricity** | **10.36** | **6.91** | **−3.45** |

At 55% efficiency, each MWh of electricity requires about 1.82 MWh of gas. The €3 increase in fuel price therefore adds **€5.45/MWh** to generation cost. Power recovers €2 of that increase, leaving the generator’s indicative margin **€3.45/MWh lower**.

### What I would tell the desk

> The gas move has squeezed the clean spark spread. I’d first check whether Norwegian deliveries actually fell and whether the outage overlaps the contract period. If lower flows persist and wind output weakens, I’d watch for German power to recover more of the fuel cost. A quick restart, stronger imports or higher renewable output would weaken that view.

### Checks before publishing the note

1. **Supply** — Compare the outage notice with physical flows at the affected landing point. Check whether LNG send-out or other pipelines offset the loss.
2. **Demand** — Compare the latest heating degree day forecast with the previous run and check German consumption against seasonal levels.
3. **Storage** — Compare recent net injections with the daily rate required to reach the selected storage target.
4. **Prices** — Match delivery periods, currencies and quote times. Flag any spread calculated from prior settlements.

## Dashboard

**Python · FastAPI · JavaScript · Plotly**  
The dashboard interface is in German. The frontend uses vanilla JavaScript and a local copy of Plotly.

| Market question | Dashboard coverage |
|---|---|
| Where has the forward curve moved? | TTF, THE, NBP, JKM and Henry Hub across months, quarters, seasons and calendar years. Compare with the previous day, week, month or three months in EUR/MWh or USD/MMBtu. |
| Is the move local or global? | THE–TTF, NBP–TTF, JKM–TTF, TTF–Henry Hub and TTF as a share of Brent. Check each spread against its one-year range and percentile. |
| How does the market value storage? | Front-month, quarterly, winter–summer, storage and calendar spreads alongside EU and country inventories, prior-year levels and five-year ranges. |
| Which fuel is cheaper for power generation? | Gas and coal short-run marginal costs, the fuel-switch price and clean spark and dark spreads against German baseload power. |
| Which destination offers a higher LNG netback? | US Gulf cargo economics for Northwest Europe and Northeast Asia, with adjustable freight, regasification and feedgas assumptions. |
| Where is supply changing? | Norwegian landing points, Algeria, TAP, TurkStream, Libya, UK–Continent net flows, Gassco notices and LNG send-out by country. |
| How is demand changing? | German THE spot and balancing prices, SLP and RLM consumption, demand-weighted weather forecasts, heating degree days and wind. |
| What is happening outside Europe? | Global front-month prices, US storage and Henry Hub spot prices. |

## Methodology

### Fuel costs and carbon

The dashboard estimates short-run marginal cost (SRMC) per MWh of electricity. Efficiency is expressed as a fraction. The EU allowance (EUA) price uses the December contract for the delivery year.

| Measure | Calculation |
|---|---|
| Gas SRMC | `(TTF + EUA × 0.184) / gas efficiency` |
| Coal SRMC | `(API2 / EURUSD / 6.978 + EUA × 0.341) / coal efficiency` |
| Clean spark spread | `German baseload power − gas SRMC` |
| Clean dark spread | `German baseload power − coal SRMC` |

These spreads approximate the margin after fuel and emissions costs. Start-up costs, operating constraints and other plant expenses can change actual profitability.

<details>
<summary><strong>Contract pricing, spreads and units</strong></summary>

- Use today’s settlement when available, then today’s last trade, then the prior settlement.
- Use prior settlements for both legs if either has no trade today or the last trades are more than 60 minutes apart.
- Build missing strips from complete component contracts, weighting by delivery days. An asterisk marks reconstructed strips.
- Dashboard conversions are 1 MMBtu = 0.29307107 MWh, 1 therm = 29.3071 kWh and 1 million cubic metres = 10.57275 GWh. The volume conversion assumes a fixed calorific value.

</details>

<details>
<summary><strong>LNG netbacks, storage and pipeline flows</strong></summary>

- Northwest Europe netback = TTF − regasification − freight.
- Northeast Asia netback = JKM − freight.
- Indicative feedgas margin = higher netback − Henry Hub factor × Henry Hub price. Align currencies and units before comparing routes. Check toll assumptions separately.
- Required daily net injection = (0.90 × working gas capacity − current stock) / days remaining. The 90% level is the dashboard’s reference scenario. The historical band compares each calendar day with the preceding five years.
- Norwegian flows use entry-side ENTSOG data. Identical same-day reports at one terminal count once. Incomplete recent gas days are excluded.

</details>

<details>
<summary><strong>Weather and heating demand</strong></summary>

Country weights approximate residential and commercial gas demand. City weights approximate population. The dashboard calculates heating degree days separately for each city and ensemble member using `18 − T` when temperature is at or below 15°C, and zero above that threshold.

The weather module adjusts GFS and GEFS forecasts against ECMWF by city. Temperature reference periods are 1991–2020 and 2016–2025. Rebuild the local normals with `python scripts/build_normals.py`.

</details>

## Data sources

| Provider | Data | Access |
|---|---|---|
| ICE | Delayed futures quotes and settlements for gas, LNG, power, coal, Brent and emissions | Public website, non-commercial use only |
| GIE AGSI+ and ALSI | Gas storage and LNG send-out | `GIE_API_KEY` |
| ENTSOG | Physical pipeline flows | No key |
| Trading Hub Europe | German day index, balancing prices and consumption | No key |
| Gassco | Urgent Market Messages (UMMs) | Latest approximately 10 messages |
| Open-Meteo | ECMWF, GFS and ensemble forecasts | Optional `OPEN_METEO_API_KEY` |
| Meteostat | Temperature normals | Prebuilt in `data/normals.json` |
| US Energy Information Administration | Henry Hub spot and US storage | `EIA_API_KEY` |
| ECB and Yahoo Finance | Exchange rates and continuous front-month history | No key |

**Data limitations** — ICE quotes are delayed. The latest Gassco messages cannot reconstruct a full outage history. THE day index and SLP figures for the current and next gas day are preliminary.

## Setup

### Windows PowerShell

Run the upstream application from a terminal with Python and Git installed.

```powershell
git clone https://github.com/ak16o7/ttf-gas-desk.git
Set-Location ttf-gas-desk
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-dev.txt
$env:EIA_API_KEY = Read-Host "EIA API key"
$env:GIE_API_KEY = Read-Host "GIE API key"
.\.venv\Scripts\python.exe -m uvicorn app.main:app --reload --port 8000
```

Open [localhost:8000](http://localhost:8000). Stop the server with **Ctrl+C** and run the tests in the same terminal.

```powershell
.\.venv\Scripts\python.exe -m pytest
```

<details>
<summary><strong>Linux and macOS setup with Bash</strong></summary>

```bash
git clone https://github.com/ak16o7/ttf-gas-desk.git
cd ttf-gas-desk
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements-dev.txt
read -rs -p "EIA API key: " EIA_API_KEY
echo
read -rs -p "GIE API key: " GIE_API_KEY
echo
export EIA_API_KEY GIE_API_KEY
python -m uvicorn app.main:app --reload --port 8000
```

After stopping the server, run `python -m pytest`.

</details>

### Configuration and deployment

Set the two required API keys in the environment. Keep credentials out of version control. The instrument definitions, weather baskets, weights and model assumptions are in `app/config.py`.

| Optional variable | Purpose |
|---|---|
| `DASHBOARD_USERNAME` and `DASHBOARD_PASSWORD` | Enable HTTP Basic authentication |
| `POWER_DESK_URL` | Set the header link to a power dashboard |
| `CACHE_DIR` | Override the default cache directory at `/tmp/gas-desk-cache` |
| `OPEN_METEO_API_KEY` | Use the Open-Meteo customer API |

For Render, select **New → Blueprint**, choose the repository containing `render.yaml` and configure the environment variables when prompted.

## Credits and usage

[TTF Gas Desk](https://github.com/ak16o7/ttf-gas-desk) is the original dashboard, distributed under the MIT licence. Retain the original copyright and licence notice when redistributing the code. The data providers’ terms apply separately.

**Guguloth Sai Poojith** · Portfolio case study and illustrative market analysis. The figures above are educational examples, not live quotes or investment advice.