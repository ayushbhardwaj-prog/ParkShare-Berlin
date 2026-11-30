# ParkShare Berlin

### Smart parking discovery and private parking-space sharing prototype

ParkShare Berlin is a web-based prototype for discovering parking options across Berlin and for listing privately owned parking spaces. The interface brings map-based discovery, renter/owner account flows, booking navigation and demo verification screens into one application.

> **Project status:** University project prototype. It is not a live booking or payment service. Availability and listing information should be checked independently.

## Screenshots

### Find parking
![ParkShare Berlin parking map](screenshots/parking-map.jpg)

The discovery view displays a Berlin map with parking markers and a nearby-parking list. The screenshot shows OpenStreetMap-sourced parking records and tariff information.

### Sign in
![ParkShare account sign-in](screenshots/sign-in.jpg)

The account dialog provides sign-in and account-creation entry points for renters and parking-space owners.

### List a private parking space
![List your private parking spot](screenshots/list-parking-spot.jpg)

The listing form captures a title, parking type, Berlin address, coordinates, daily price, availability dates and a demo proof-of-ownership/authorization document.

### Verification center
![ParkShare verification center](screenshots/verification-center.jpg)

The verification screen demonstrates renter driving-licence and parking-owner document submission flows. The interface explicitly identifies these as demo checks; it does not provide real identity verification or secure document storage.

## Features shown in the prototype

- Map-based parking discovery across Berlin.
- Nearby parking results and parking-category filters.
- Browser location action in the parking-discovery interface.
- Sign-in and account-creation interface.
- Separate renter and owner account concepts.
- Private parking-space listing form.
- Booking and verification navigation.
- Demo document-submission flows for renters and parking owners.
- Parking data import script for Berlin parking information.

## Technology

- **Backend:** Python, Flask, Flask-CORS
- **Frontend:** HTML, CSS and JavaScript
- **Mapping:** Leaflet and OpenStreetMap
- **Data storage:** SQLite (local development)
- **HTTP requests:** Requests

## Repository structure

```text
ParkShare-Berlin/
├── app.py
├── parkshare_app_auth_bookings.py
├── import_berlin_parking.py
├── parkshare_berlin_auth_booking_frontend.html
├── requirements.txt
├── .gitignore
├── README.md
└── screenshots/
    ├── parking-map.jpg
    ├── sign-in.jpg
    ├── list-parking-spot.jpg
    └── verification-center.jpg
```

## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/ayushbhardwaj-prog/ParkShare-Berlin.git
   cd ParkShare-Berlin
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   ```

   Windows PowerShell:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   macOS/Linux:

   ```bash
   source .venv/bin/activate
   ```

3. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

4. Start the Flask backend using the entry point configured in the source code:

   ```bash
   python app.py
   ```

5. Open `parkshare_berlin_auth_booking_frontend.html` in a browser or serve it with a local development server, following the backend URL/configuration used by the frontend.

> **Note:** The exact local run configuration may depend on the current Flask entry point and frontend API URL. Check the source configuration if the frontend cannot reach the backend.

## Data and privacy

The local SQLite database is intentionally excluded from this public repository. Run the project’s data-import workflow locally if you need to populate a development database. Do not commit real user records, credentials, private documents or production secrets.

The verification interface labels document submission as a demo and states that files are not uploaded or securely stored. Use dummy documents only when demonstrating this prototype.

## Future work

- Add a documented, repeatable database initialization and seed-data workflow.
- Improve parking search, filtering and distance-based discovery.
- Add reliable availability updates and booking lifecycle handling.
- Implement secure document storage and a real verification provider before handling genuine identity documents.
- Add automated tests, deployment configuration and API documentation.

## Developer

**Ayush Bhardwaj**  
GitHub: [ayushbhardwaj-prog](https://github.com/ayushbhardwaj-prog)

---

*ParkShare Berlin is an academic software-development prototype.*
