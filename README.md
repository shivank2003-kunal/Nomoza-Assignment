
# Namoza Developer Assignment – Premium Submission

## Project Overview
This project implements the three deliverables requested in the Namoza Developer Assignment for OrthoNow:
1. GTM & GA4 Event Tracking Strategy
2. High-conversion Landing Page
3. CRM Integration Design

## Repository Structure

```
index.html
Task1_GTM_Schema.md
Task3_Integration_Design.md
assets/
README.md
```

## Technologies Used
- HTML5
- CSS3
- Vanilla JavaScript
- Google Tag Manager
- Google Analytics 4
- Google Ads (Conversion Import)
- HubSpot CRM (Architecture)
- Karix WhatsApp Business API (Architecture)

## Landing Page Features
- Mobile responsive
- Conversion-focused layout
- Name & Phone form
- Thank-you state without reload
- `window.dataLayer.push()` on successful submission
- Console verification

## GTM Tracking
Tracks:
- Booking funnel (Step 1–3)
- Consultation submission
- Call Now clicks
- WhatsApp clicks
- PDF downloads
- Clinic page views
- Blog scroll depth

## Integration Flow
Landing Page → Backend API → HubSpot CRM → Karix WhatsApp API → GTM → GA4 → Google Ads

## How to Run
1. Open `index.html`.
2. Submit the form.
3. Verify the Thank You state.
4. Open Developer Tools → Console to confirm the `consultation_form_submitted` dataLayer event.

## Notes
This project was built to demonstrate frontend implementation, GTM tracking design, and integration architecture based on the assignment requirements.
