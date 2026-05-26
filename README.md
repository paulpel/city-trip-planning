# CityTripPlanner

A Flask web app that builds an optimal day-trip itinerary for a city. You pick a
time window, budget, starting point on the map and per-category preferences; the
backend then solves the resulting **multi-criteria optimisation problem** and
returns the best schedules with routes, costs and timings.

## How it works

- **Ant Colony Optimisation (ACO)** explores routes over the city's attraction
  graph, respecting hard constraints (budget, opening hours, time window).
- A **Pareto front** keeps only non-dominated candidate itineraries.
- **AHP (Analytic Hierarchy Process)** ranks the survivors using the pairwise
  preference weights you set, and the top itineraries are rendered with
  interactive Leaflet maps.

Attractions are read from `app/data/attractions_<city>.json` (Rome is included
as a worked example).

## Setup

```bash
git clone https://github.com/paulpel/City-trip-planning.git
cd City-trip-planning

uv venv && source .venv/bin/activate      # or: python -m venv venv && source venv/bin/activate
uv pip install -r requirements.txt
```

### Configuration

The app reads secrets from the environment / a config file — nothing sensitive
is committed:

| What | Where | Notes |
|------|-------|-------|
| openrouteservice key | `config/config.cfg` → `[ORS] api_key = ...` | Free key from <https://openrouteservice.org/> |
| Mapbox token | `MAPBOX_TOKEN` env var | Used for walking-route rendering on the results page |
| Flask session key | `FLASK_SECRET_KEY` env var | Optional; a random per-process key is used if unset |

```bash
export MAPBOX_TOKEN="pk.your_mapbox_token"
export FLASK_SECRET_KEY="$(python -c 'import secrets; print(secrets.token_hex(16))')"
```

> The Excel-export button needs `table2excel.js` placed in `app/static/`
> (download from <https://github.com/rusty1s/table2excel/tree/master/dist>).

## Run locally

```bash
cd app
python app.py
# open http://localhost:5000
```

## Tech stack

Python · Flask · ahpy (AHP) · openrouteservice & geopy (distances) ·
Leaflet.js (maps) · custom Ant Colony Optimisation.
