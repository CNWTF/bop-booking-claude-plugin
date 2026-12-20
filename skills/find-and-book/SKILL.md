---
name: find-and-book
description: Search local service businesses in Taiwan on BOP, inspect services and pricing, check open time slots, and request or complete a booking safely.
---

# Find and Book on BOP

Follow this workflow when a user wants to discover local services, compare options, check availability, or make a booking in Taiwan:

1. **Search**: Call `search_businesses` with the user's keywords, city/district, or category. Present matching businesses concisely with IDs, locations, and categories.
2. **Inspect**: Call `get_business` with the chosen `business_id` to retrieve services, pricing, weekly schedules, cancellation policies, and payment mode (`venue` or `online`).
3. **Check open slots**: Call `get_availability` for the target `business_id` and `service_id` (dates in `Asia/Taipei`, up to 14 days ahead).
4. **Confirm before booking**: Before calling `request_booking`, summarize the exact business name, service, time slot (`Asia/Taipei`), quantity, price, payment mode, and cancellation cutoff, then ask the user to confirm and supply their name, mobile phone number, and email address.
5. **Submit**: Call `request_booking` with a unique `idempotency_key`. Return the booking ID, status, and **status token** so the user can check, modify, or cancel it later.
6. **Online payment (when applicable)**: If a booking requires online payment, provide the checkout link or call `complete_booking` only when the user explicitly confirms payment authorization. If the user prefers to book directly in a browser, call `get_booking_link`.

## Guardrails

- Never invent `business_id`, `service_id`, `slot`, or prices. Always read them from tool results.
- Do not put health, injury, or medical details in booking notes; BOP is not a medical service.
- Always state timestamps in `Asia/Taipei`.
