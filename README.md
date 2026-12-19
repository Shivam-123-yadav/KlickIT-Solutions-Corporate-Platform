# KlickIT Solutions — Corporate Website & Service Booking Platform

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white) ![Cashfree](https://img.shields.io/badge/Cashfree-6933D3?style=flat-square&logo=razorpay&logoColor=white) ![Twilio](https://img.shields.io/badge/Twilio-F22F46?style=flat-square&logo=twilio&logoColor=white)

The live corporate website for **KlickIT Solutions**, a multi-brand electronics repair company. Visitors
can book an onsite technician visit (with online advance payment) or an offsite drop-off service. Every
booking produces a PDF confirmation that is sent to the customer and the admin team over WhatsApp and email.

**Live:** https://klickit.co.in/

---

## Screenshots

<img width="100%" alt="Home page" src="https://github.com/user-attachments/assets/2e83218f-40a9-469f-9c8d-60ce0ad89275" />
<p align="center"><em>Home page</em></p>

<img width="100%" alt="Brand selection" src="https://github.com/user-attachments/assets/ea226284-e4da-4819-9127-36251dd720a1" />
<p align="center"><em>Brand selection</em></p>

<img width="100%" alt="Booking form" src="https://github.com/user-attachments/assets/5e0fd303-28f8-4bb5-bf57-5c74f46414b1" />
<p align="center"><em>Booking form</em></p>

<img width="100%" alt="Booking confirmation" src="https://github.com/user-attachments/assets/992d00c2-9988-41ab-ade8-b9f52a5610e9" />
<p align="center"><em>Booking confirmation</em></p>


---

## Features

- **Two booking flows**
  - *Offsite* — customer drops the device at a service centre; booking is confirmed immediately
  - *Onsite* — technician visits the customer; an advance is paid online through Cashfree
- **Brand-specific booking pages** — `/<brand>/book-now/` pre-fills the brand and logo
- **Slot availability API** — `api/check-onsite-availability/` and `api/check-offsite-availability/`
  block holidays (managed in admin) and already-full slots
- **Cashfree payments** — server creates the payment session; a **webhook** (`api/cashfree-webhook/`)
  confirms the payment server-side, so a booking is never marked paid from the browser alone
- **PDF confirmations** generated with ReportLab
- **Notifications** — WhatsApp (Twilio) and HTML email to the customer and admins
- **Google reviews** shown on the site, collected with a Selenium scraper
- Legal pages: privacy, terms, refund, cancellation and shipping policies (required by the payment gateway)

---

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Python, Django 5 |
| Database | MySQL |
| Frontend | Django templates, HTML, CSS, Bootstrap, JavaScript |
| Payments | Cashfree Payment Gateway (session API + webhook) |
| Messaging | Twilio WhatsApp API, Django email |
| Documents | ReportLab (PDF) |
| Scraping | Selenium |

---

## Onsite Booking Flow

```
Booking form ──► POST /api/onsite-booking/
                   │  validate + save booking (status: pending)
                   │  create Cashfree payment session
                   ▼
            Cashfree checkout ──► customer pays
                   │
                   ├──► /success/          (user redirect — shows status)
                   └──► /api/cashfree-webhook/   (server-to-server — source of truth)
                             │ mark booking paid
                             │ generate PDF (ReportLab)
                             └► WhatsApp + email to customer and admins
```

---

## Project Structure

```
klickit_booking/     Project settings and root URLs
bookings/
  models.py          OnsiteVisitService, OffsiteVisitService, CashfreePayment, Holiday
  views.py           Pages, booking APIs, availability checks, payment webhook
  utils.py           PDF generation, email, payment-method formatting
  scrape_google_reviews.py
  templates/         Booking pages, emails, PDF templates
templates/           Base layout and shared includes
```

---

## Local Setup

**Prerequisites:** Python 3.10+, pip, MySQL server

```bash
git clone https://github.com/Shivam-123-yadav/KlickIT-Solutions-Corporate-Platform.git
cd KlickIT-Solutions-Corporate-Platform

python -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

pip install -r requirements.txt
```

### Configuration

Secrets are read from environment variables, never committed. Copy the template and fill it in:

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `DJANGO_SECRET_KEY` | Django cryptographic signing key |
| `DJANGO_DEBUG` | `True` locally, `False` in production |
| `DJANGO_ALLOWED_HOSTS` | Comma-separated hostnames, e.g. `localhost,127.0.0.1` |

Database, Cashfree and Twilio credentials are configured in `klickit_booking/settings.py`. Use Cashfree
**sandbox** keys for local testing.

### Run

```bash
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

Open http://127.0.0.1:8000/ (admin panel at `/admin/`).

---

## Author

**Shivam Yadav** — Python / Django Developer · [GitHub](https://github.com/Shivam-123-yadav)
