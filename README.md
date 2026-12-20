# BOP — Claude Plugin

Connect Claude to **BOP** to discover local service businesses in Taiwan, inspect services and pricing, check open time slots, and request, complete, modify, check, or cancel bookings directly from chat. No account or sign-in is required.

## What It Does

This plugin connects to the remote BOP MCP server (`https://mcp.srct.tw/mcp`) over Streamable HTTP. No local code, `npx`, or `uvx` process runs on your machine.

Available tools (9):

- `search_businesses` — Search listed businesses by keyword, city/district, or category.
- `get_business` — Retrieve a business's services, prices, schedules, policies, and payment mode.
- `get_availability` — Check open time slots for the next 14 days (`Asia/Taipei`).
- `request_booking` — Submit a booking request with name, phone, and email.
- `complete_booking` — Complete eligible online-payment bookings.
- `modify_booking` — Reschedule or update an existing booking using its booking ID and status token.
- `get_booking_status` — Check the status of an existing booking using its booking ID and status token.
- `cancel_booking` — Cancel a booking before the business's cancellation cutoff using its booking ID and status token.
- `get_booking_link` — Return a direct browser booking link for a business or service.

Included skills:

- **`find-and-book`**: Guides discovery, availability checks, explicit pre-booking confirmation, and online-payment/link handoff.
- **`manage-my-booking`**: Guides checking status, modifying, and cancelling existing bookings safely using `booking_id` and `status_token`.

## Data Handling & Privacy

- **Personal data read/stored**: When requesting a booking, your name, mobile phone number, email address, and optional note are sent to the BOP server and shared only with the business you booked. No account sign-in or cross-business tracking is used.
- **External destinations**: This plugin sends data only to the declared remote MCP server (`https://mcp.srct.tw/mcp`).
- **Retention**: Name, phone, email, and note are removed from a booking 90 days after the appointment time. Notification delivery logs (containing only booking ID, notice type, and timestamp) are deleted after 90 days. Rate-limit counters expire within 24 hours. Payment records required by accounting or tax laws are retained as required by law.
- **Not intended for under 18**: Intended for adult users booking local services in Taiwan.
- **Privacy Policy**: https://mcp.srct.tw/privacy
- **Terms of Service**: https://mcp.srct.tw/terms
- **Support**: tc@srct.tw
