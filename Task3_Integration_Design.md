
# Task 3 – Integration Design (Premium)

## Architecture

A visitor submits the consultation form on the landing page. The frontend validates the form and sends the request over HTTPS to a secure backend API.

The backend first searches HubSpot using the patient's **phone number** before creating a contact. Since HubSpot primarily deduplicates by email, implementing phone-based lookup in the backend prevents duplicate patient records when email is not collected.

If the phone number already exists, the backend updates the existing contact. Otherwise, it creates a new contact with:
- Name
- Phone Number
- Clinic Preference
- Source = Google Ads – Consultation Landing Page
- Lead Status = New Enquiry

After HubSpot confirms success, the backend asynchronously triggers the Karix WhatsApp Business API to send a confirmation message. In parallel, GTM pushes `consultation_form_submitted` to GA4, which is imported into Google Ads as the primary optimization conversion.

**Architecture**

Landing Page → Backend API → HubSpot CRM API → Karix WhatsApp API → GTM → GA4 → Google Ads

## Why Direct API Instead of Zapier/Make?

A direct backend integration provides:
- Better security
- Lower latency
- Full control over retries
- Easier logging
- Better scalability
- No dependency on third-party automation platforms

## Biggest Failure Point

HubSpot API failure is the highest-risk point because it can prevent CRM creation and downstream messaging.

### Fallback

- Save every lead in a database/message queue.
- Retry automatically with exponential backoff.
- Log failures.
- Notify administrators after repeated retry failures.

## WhatsApp SLA (2 Minutes)

Possible causes of delay:
- Network issues
- HubSpot timeout
- Karix API outage
- Rate limiting
- Backend downtime

### Monitoring

Track:
- Request timestamp
- API response time
- Delivery status
- Retry count

Create alerts if delivery exceeds two minutes. Display metrics in a monitoring dashboard to ensure SLA compliance.
