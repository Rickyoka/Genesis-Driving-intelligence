# Genesis-Driving-intelligence
Driving Intelligence is a Flask-based concept prototype of a Genesis-dedicated driving companion. It recommends roads by a transparent "Fun Driving Score", learns from your driving reports, turns map-API routes into slow/stop/accelerate guidance, shows corner-by-corner cues on a navigation-linked HUD, rewards visits with geofenced stamps and points, and aggregates consented, anonymised data for future high-performance models. It ships with a synthesized engine-start intro, 143 automated tests, and a strict security baseline (CSP without inline scripts, CSRF, parameterised SQL, sanitised uploads).

## Documentation

- [Full project documentation (Korean)](driving_intelligence/README.md) — features, setup and limitations.

This is an independent concept prototype, not an official Genesis or Hyundai application.

## Quick start (macOS / Linux)

From a local clone of this repository, run:

```bash
cd driving_intelligence
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python run.py
```

Open http://127.0.0.1:5000 in your browser. This starts the local development server for the prototype, not a production or in-vehicle deployment.

To run the test suite from the same directory:

```bash
python -m pytest -q
```

For a server-free preview, open [the standalone HUD simulator](driving_intelligence/standalone/genesis_hud_simulator.html) from your local clone in a browser.
