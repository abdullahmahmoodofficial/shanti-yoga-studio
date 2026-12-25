# Shanti Yoga Studio

Website **#39 of the 100 Websites Challenge** — a complete, professional
website for a yoga studio in Lahore, Pakistan.

Built by **Abdullah Mahmood**.

## What it is

A six-page yoga studio website for **Shanti Yoga Studio**:

- **Home** (`index.html`) — hero with open-now badge, why Shanti,
  popular classes preview, booking banner, testimonials
- **Classes** (`services.html`) — nine classes with fixed Rs. drop-in prices
  and a filter by category (All / Flow / Calm / Special):
  Sunrise Hatha Yoga (Rs. 1,500), Vinyasa Flow (Rs. 2,000),
  Power Yoga (Rs. 2,000), Yin Yoga & Stretch (Rs. 1,800),
  Meditation & Breathwork (Rs. 1,000), Restorative Yoga (Rs. 1,800),
  Prenatal Yoga (Rs. 2,500), Yoga for Beginners (Rs. 1,200),
  Kids Yoga (Rs. 1,000); plus a weekly schedule — morning batches
  from 7:00 AM, evening batches until 9:00 PM, Sunday mornings only
- **Instructors** (`stylists.html`) — three senior instructors with
  specialties and a specialty filter: Amina Raza (Founder & Senior
  Instructor, Hatha & Vinyasa, 12 yrs, RYT-500), Sara Khan (Prenatal &
  Restorative Specialist, 9 yrs, RPYT), Bilal Ahmed (Power Yoga &
  Meditation Coach, 8 yrs). "Book with" links pre-select the
  instructor on the booking page
- **Booking** (`booking.html`) — three clear steps: pick class &
  instructor, see the price live, then submit. The class price,
  extras (Yoga Mat Rental Rs. 300, Private Session Rs. 5,000,
  Meditation Add-on Rs. 1,000) and total update live; a submitted
  booking gets a reference like `SY-XXXXXX` and a one-tap WhatsApp
  confirmation to the studio
- **About** (`about.html`) — the studio's story (founded 2019),
  three memberships: Shanti Monthly (Rs. 8,000/month),
  Shanti Unlimited (Rs. 12,000/month), Shanti Quarterly
  (Rs. 30,000/3 months); testimonials (4.9★ from 720+ members)
  and FAQs
- **Contact** (`contact.html`) — 2nd Floor, Plaza 12, CCA Block,
  DHA Phase 4, Lahore. Mon–Sat 7:00 AM – 9:00 PM, Sun
  8:00 AM – 12:00 PM. Studio reception 0300 456 7890,
  hello@shantiyoga.pk, Google Maps directions, and an inquiry form

## How to run locally

No build step and no backend. Any static server works:

```bash
# Option 1 — Python (from this folder)
python3 -m http.server 8000
# then open http://localhost:8000

# Option 2 — just open index.html in a browser
```

Google Fonts (Manrope + Playfair Display) load from
fonts.googleapis.com; the site falls back to system fonts offline.

## Project structure

```text
.
├── index.html            # Home
├── services.html         # Classes + prices + category filter + schedule
├── stylists.html         # Instructors + specialty filter
├── booking.html          # Booking steps, live estimate, reference + WhatsApp
├── about.html            # Story, memberships, testimonials, FAQs
├── contact.html          # Hours, location, inquiry form
├── assets/
│   ├── css/
│   │   └── style.css     # All styles (responsive, light + dark)
│   ├── js/
│   │   └── script.js     # Menu, filters, booking form + live estimate
│   │                     # + reference + WhatsApp, inquiry form, FAQ,
│   │                     # hours highlight, open/closed badge
│   └── img/
│       ├── img-01.jpg    # Hero — yoga studio interior
│       ├── img-02.jpg    # Instructor guiding a class
│       ├── img-03.jpg    # Meditation session
│       ├── img-04.jpg    # Prenatal yoga
│       ├── img-05.jpg    # Kids yoga class
│       └── img-06.jpg    # Power yoga
├── README.md
└── .gitignore
```

## Notes

- Bookings are front-end only: the form validates the required fields
  and shows an on-page confirmation. There is no server or database.
- Prices, instructors, hours and contact details are the studio's own
  content from the finished website — please update them here if the
  studio changes them.
- The hero "Open Now" badge is time-aware: it reads the visitor's
  clock against the opening hours above.

## Challenge

This is website #39 in Abdullah Mahmood's **100 Websites Challenge**
— one professional business website at a time, following the
"Top 100 Business Website Ideas for Pakistan" list.
