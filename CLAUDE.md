# Checks

- Backend: `pip install -r backend/requirements.txt pytest`, then `python -m pytest backend/tests -q`. One file: `python -m pytest backend/tests/test_stock_services.py -q`. The tests use synthetic data, so keep them off the network.
- Frontend: `npm install` and `npm run build` in `frontend/`. There are no frontend tests, so look at UI changes in a browser, in both the ink and paper themes.
- `npm run lint` fails because the repo has no ESLint config. That isn't caused by your change.

# Gotchas

- `start.py` builds the frontend only when `frontend/dist` is missing. After a frontend change, run the build yourself or it serves the old one.
- The valuation math exists twice. `frontend/src/components/analysis/dcfMath.js` mirrors `_project` and `MIN_RATE_SPREAD` in `backend/services/dcf.py`, so change both together.
- The lens weights in `frontend/src/components/home/lenses.js` are averages taken from `backend/services/investor_sector_weights.py`. Recalculate them when those weights change.
- Filter, count and color by `classification`. `classification_label` is display text that changes with the horizon.
- Verdict colors come from `VERDICT_RING` in `frontend/src/components/three/stage.js`. `analysis.css` holds the darker set for the paper theme.
- `theme.css` loads after `index.css` and overrides its tokens, so change a color token in `theme.css`.
