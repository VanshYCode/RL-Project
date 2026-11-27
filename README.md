# Flood Response & Evacuation Planner

The `app.py` file is copied byte-for-byte from the uploaded `Flood_Response_Planner_Final (1).py`.
No application logic, UI, calculations, or hardcoded values have been changed.

## Deploy on Streamlit Community Cloud

1. Extract this ZIP.
2. Upload the contents of this folder to a GitHub repository.
3. Confirm the repository contains `app.py`, `requirements.txt`, and the complete `member4_dashboard_data/` folder.
4. Go to https://share.streamlit.io/ and sign in with GitHub.
5. Choose **Create app**, select your repository and branch, and set the main file path to `app.py`.
6. Click **Deploy**.

## Run locally

```bash
pip install -r requirements.txt
streamlit run app.py
```

## Data included

The `member4_dashboard_data/` directory contains the seven CSV/JSON/GeoJSON files read by the original application.
