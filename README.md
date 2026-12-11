# Clinic patient ID in ID reader Python

Here is a ID reader Python project in Python that handles this case. Matches a patient to their record at the front desk of a clinic.

Front desk capture, one lookup, and the record opens on a match.

I used the FaceOnLive SDK for the biometric part. Its docs cover the engine settings.

## Setup

1. Install the requirements with `pip install -r requirements.txt`.
2. Start the document service on port 8082.
3. Run `python app.py` and open http://127.0.0.1:8000. Test with documents you're allowed to use.

## Files

- `app.py`
- `requirements.txt`
- `frontend/index.html`
- `frontend/styles.css`
- `frontend/app.js`

## Things to know

The result is the raw engine JSON, so read `errorCode` and not the HTTP status.

I tested this on a couple of devices only. Your results may differ.
