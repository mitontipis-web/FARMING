# Samuel Nkoyo & Co Advocates

Official website for **Samuel Nkoyo & Co Advocates**, a law firm based in Narok, Kenya.

## About

A responsive, single-page static website built with plain HTML, CSS and JavaScript — no build step required.

## Services / Practice Areas

- Land Disputes
- Civil Litigation
- Criminal Defence
- Family Law
- Legal Consultation

## Contact

- **Office:** Nenkai Plaza, Narok, Kenya
- **Phone:** 0759 745 403

## Project structure

```
.
├── index.html      # Main page (all sections)
├── css/styles.css  # Styles and responsive layout
└── js/main.js      # Mobile nav, contact form, WhatsApp integration
```

## Running locally

It's a static site, so just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Contact form

The "Request a Consultation" form opens WhatsApp (to 0759 745 403) pre-filled with the
visitor's details so they can send their enquiry directly. No backend is required.
