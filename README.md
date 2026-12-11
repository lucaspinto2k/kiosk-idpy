# Passport kiosk check (ID reader Python)

Confirms the traveller in front of a self-service kiosk. This is the ID reader Python version, written in Python.

Kiosk takes a photo, matches it, and calls a staff member if the check fails.

The matching runs in the FaceOnLive SDK, so the images stay on your own device or server.

## Quick start

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Notes

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

Feel free to copy any of this into your own project.
