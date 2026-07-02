# Task 1 -- Final GTM Event Schema (OrthoNow)

## Objective

Implement complete Google Tag Manager (GTM) and Google Analytics 4 (GA4)
tracking for OrthoNow so every important user interaction is measurable
and marketing campaigns can be optimized.

## GTM Event Schema

  ------------------------------------------------------------------------------------------
  Event Name                    Trigger Type    Key Parameters     GA4 Report / Audience
  ----------------------------- --------------- ------------------ -------------------------
  booking_step_1                Custom Event    clinic_location,   Funnel Exploration
                                                specialty,         
                                                step_number        

  booking_step_2                Custom Event    patient_name,      Funnel Exploration
                                                preferred_date,    
                                                phone_number       

  booking_step_3                Custom Event    booking_status,    Funnel Exploration
                                                booking_id,        
                                                clinic_location    

  consultation_form_submitted   Form Submission patient_name,      Conversions
                                                phone_number,      
                                                lead_source        

  call_now_click                Click Trigger   phone_number,      Engagement
                                                page_name,         
                                                button_location    

  whatsapp_click                Click Trigger   page_name,         Engagement
                                                campaign,          
                                                device_type        

  patient_guide_download        Form Success    guide_name,        Lead Generation
                                                phone_number,      
                                                page_url           

  clinic_page_view              Page View       clinic_name, city, Pages & Screens
                                                page_url           

  blog_scroll_25                Scroll Depth    article_title,     Engagement
                                                scroll_depth,      
                                                category           

  blog_scroll_50                Scroll Depth    article_title,     Engagement
                                                scroll_depth,      
                                                category           

  blog_scroll_75                Scroll Depth    article_title,     Engagement
                                                scroll_depth,      
                                                category           

  blog_scroll_100               Scroll Depth    article_title,     Engagement
                                                scroll_depth,      
                                                category           

  session_start                 Automatic       source, medium,    Acquisition
                                                campaign           

  first_visit                   Automatic       landing_page,      User Acquisition
                                                source, device     

  file_download                 Link Click      file_name,         Events
                                                file_type,         
                                                page_url           
  ------------------------------------------------------------------------------------------

------------------------------------------------------------------------

# Booking Funnel Tracking

## Step 1

User selects clinic location and speciality.

**Trigger** Custom Event: `booking_step_complete`

``` javascript
window.dataLayer = window.dataLayer || [];
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 1,
  step_name: "location_specialty_selected",
  clinic_location: "Bengaluru",
  specialty: "Orthopaedics"
});
```

## Step 2

User enters personal information.

**Trigger** Custom Event: `booking_step_complete`

``` javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 2,
  step_name: "patient_details_entered",
  patient_name: "John Doe",
  phone_number: "9876543210",
  preferred_date: "2026-07-15"
});
```

## Step 3

Booking successfully confirmed.

**Trigger** Custom Event: `booking_step_complete`

``` javascript
window.dataLayer.push({
  event: "booking_step_complete",
  step_number: 3,
  step_name: "booking_confirmed",
  booking_id: "BK100234",
  booking_status: "Confirmed",
  clinic_location: "Bengaluru"
});
```

------------------------------------------------------------------------

# Funnel Drop-off Measurement

GA4 Funnel Exploration Steps:

1.  Booking Step 1 Completed
2.  Booking Step 2 Completed
3.  Booking Step 3 Completed
4.  consultation_form_submitted

This helps identify users who abandon the booking process at each stage.

------------------------------------------------------------------------

# GTM Configuration

## Tags

-   GA4 Configuration Tag
-   GA4 Event Tag -- booking_step_complete
-   GA4 Event Tag -- consultation_form_submitted
-   Google Ads Conversion Tag

## Triggers

-   Custom Event: booking_step_complete
-   Form Submission
-   Click Trigger (Call Now)
-   Click Trigger (WhatsApp)
-   Scroll Depth Trigger
-   Page View Trigger

## Variables

-   Page URL
-   Page Path
-   Click URL
-   Click Text
-   Form ID
-   Device Category
-   Campaign Source

------------------------------------------------------------------------

# Google Ads Conversion

**Import:** `consultation_form_submitted`

### Why?

This event represents a completed consultation enquiry and is the
strongest lead-quality signal. Call clicks and WhatsApp clicks show
intent, but they do not guarantee that a lead has been submitted.

------------------------------------------------------------------------

# Developer Implementation Notes

-   GTM cannot automatically detect multi-step booking forms.
-   The frontend developer must fire `window.dataLayer.push()` after
    each successful booking step.
-   GTM listens for these custom events and forwards them to GA4 and
    Google Ads.
-   Each booking step should include consistent parameter names to
    enable accurate funnel reporting.

------------------------------------------------------------------------

# Architecture Flow

Visitor

↓

Booking Form

↓

Frontend JavaScript

↓

window.dataLayer.push()

↓

Google Tag Manager

↓

GA4 + Google Ads

↓

Funnel Reports & Conversions
