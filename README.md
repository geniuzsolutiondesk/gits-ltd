# GITS Ltd website

A lightweight, responsive landing page for Geniuz Information and Technology Solution Limited. It is a static site: no build step, package install, server-side form, or database is required.

Live site: <https://geniuzinfotechsolution.pages.dev>

## Preview locally

From this folder, run:

```powershell
python -m http.server 5174
```

Then open <http://localhost:5174>.

## Service request flow

The form prepares an enquiry in WhatsApp with the customer's name, phone number, selected service, notes, and (when selected) the filename. The customer reviews the message, attaches any file directly in WhatsApp, and presses **Send**. The website does not upload files or track requests. GITS Ltd needs to reply to the WhatsApp conversation to confirm requirements, fees, and next steps.

The customer feedback form prepares a WhatsApp message with the selected service, satisfaction rating, and optional name and comments. Feedback is delivered only when the customer reviews the message and presses **Send** in WhatsApp; the website does not store submissions.

## Before public release

- Confirm the company name, RC number, address, phone number, email, and listed services.
- Confirm that the service descriptions accurately reflect GITS Ltd's role, especially for CAC and vehicle documentation.
- Decide how the team will respond to enquiries and handle customer documents received through WhatsApp.
- Publish the static files to the chosen hosting provider and connect the business domain if available.
