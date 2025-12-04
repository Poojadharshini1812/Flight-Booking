# SkyRoute - Flight Booking (Django Demo)
## What is included
- Django project `flight_booking` with app `booking`
- Attractive Bootstrap-based frontend (CDN) with landing page, login, flight list, booking and demo payment pages
- `booking/fixtures/flights.json` containing 10 sample flights
- `requirements.txt`
## Setup (run in VS Code terminal)
1. Create virtual env and activate:
   - `python -m venv venv`
   - Windows: `venv\Scripts\activate`  mac/linux: `source venv/bin/activate`
2. Install requirements:
   - `pip install -r requirements.txt`
3. Run migrations:
   - `python manage.py migrate`
4. (Optional) Create a superuser to access admin:
   - `python manage.py createsuperuser`
5. Load sample flights:
   - `python manage.py loaddata booking/fixtures/flights.json`
6. Run server:
   - `python manage.py runserver`
7. Open http://127.0.0.1:8000 in your browser.
## Demo login
- Create a user via `createsuperuser` or the admin site (`/admin/`) to login and book.
## Notes
- Payment is mocked for demo purposes (no gateway).
- Feel free to style further or add features like search filters, pagination, or Stripe integration.
