# Russia Exposure Reporter — Fix Kit

This kit pins Python to 3.11 and includes the optimized app files to avoid blank screen issues on Streamlit Cloud.

## Files
- `app.py` — full optimized Streamlit app (fast startup mode ON by default)
- `requirements.txt` — lean dependencies for quick build
- `runtime.txt` — **pins Python to 3.11** (avoids Python 3.13 edge cases)
- `README.md` — these instructions

## Deploy steps (copy-paste)
1. Create a new GitHub repo (e.g., `russia-exposure-app`).
2. Upload *these four files* to the root of the repo:
   - `app.py`
   - `requirements.txt`
   - `runtime.txt`
   - `README.md`
3. On Streamlit Cloud → **New app** → select your repo.
   - **Main file path:** `app.py`
   - Branch: `main`
4. Click **Deploy**.
5. In the sidebar, keep **Fast startup mode** checked.
6. Type a company → click **Generate report**.

If the app still shows a blank page:
- App page → **… → Clear cache** → **Rerun**.
- Try a private/incognito window.
- Open **… → View logs** and look for `ModuleNotFoundError` or `SyntaxError`.

_Last updated: 2025-08-15T13:00:55.638544Z_
