# Restaurant Booking Workflow using n8n

An AI-powered restaurant table booking assistant built with n8n, OpenAI, Google Sheets and Gmail.

## Features
- 💬 Chat-based booking assistant (also works from a website form via webhook)
- ✅ Live availability and capacity check
- 🔒 Write-then-verify to reduce double bookings
- 📧 Confirmation emails
- ❌ Cancel a booking (Booking ID + email verification)
- 🔁 Reschedule with availability check
- 🔎 Look up a booking
- ⏰ Automatic email reminder 1 hour before the booking

## Workflows
| File | Purpose |
|---|---|
| `restaurant-booking.json` | New booking, confirmation, cancel, reschedule, lookup |
| `restaurant-booking-email-reminders.json` | Sends a reminder 1 hour before the booking |

## Setup
1. Import both JSON files into n8n (Workflows → Import from file).
2. Create a Google Sheet with two tabs: **Bookings** and **Customers**.
3. Select your sheet in every Google Sheets node.
4. Connect your own OpenAI, Gmail and Google Sheets credentials.
5. Edit the restaurant name, hours, capacity and admin email in the **Config & Normalize** node.

## Google Sheet columns
**Bookings:** Booking_ID, Customer_ID, Customer_Name, Email, Phone, Booking_Date, Booking_Time, Meal_Type, Guests, Special_Requests, Status, Created_At, Updated_At, Reminder_Status, Reminder_Sent_At, Cancellation_Status

**Customers:** Customer_ID, Customer_Name, Email, Phone, First_Booking_Date, Last_Booking_Date, Total_Bookings

## Known limitations
- Google Sheets is not a real database, so writes are not atomic. Heavy simultaneous bookings could double-book.

## Tech stack
n8n · OpenAI · Google Sheets · Gmail
