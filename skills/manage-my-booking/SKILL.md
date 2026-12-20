---
name: manage-my-booking
description: Check the status of an existing BOP booking, reschedule or modify it, or cancel it before the business's cancellation cutoff using the booking ID and status token.
---

# Manage My Booking on BOP

Use this workflow when a user wants to inspect, modify, or cancel an existing reservation:

1. **Verify ownership**: Always require the user's exact `booking_id` and `status_token` (provided when the booking was created). Never attempt to look up or cancel another person's booking without both credentials.
2. **Check status**: Call `get_booking_status` to display the current status, business, service, time slot (`Asia/Taipei`), payment status, and cancellation cutoff.
3. **Modify or reschedule**: Before calling `modify_booking`, confirm the new slot/quantity and any fee/policy impact with the user.
4. **Cancel**: Before calling `cancel_booking`, clearly summarize the exact `booking_id`, business, service, time slot, and whether cancellation is irreversible or involves a fee-adjusted refund (for online-paid bookings), then obtain explicit confirmation from the user.

## Guardrails

- Never guess or fabricate a `booking_id` or `status_token`.
- If the cancellation cutoff has passed, explain that online cancellation is no longer available and advise contacting the business directly.
