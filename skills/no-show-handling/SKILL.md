---
name: no-show-handling
description: Handle a guest who booked through Booking.com, Agoda or directly and did not arrive. Use when the user mentions a no-show, a guest who didn't come, an empty prepaid room, whether to refund an advance, reselling a room, or marking no-shows in the OTA extranet. Differentiator - a call-first, policy-first routine from a working budget-hotel manager, covering the guest call, the refund decision, reselling the room the same night, and when to mark the no-show so complaints and refunds are settled first.
---

# No-Show Handling

A no-show is two problems at once: a guest relationship and an empty room. Handle them in this order: **check your check-in time, call the guest an hour before it, hold the room if they're late, call again after the time they gave (or an hour after check-in), confirm the no-show, apply the policy, resell the room, mark the no-show only once complaints are settled.**

These steps come from a manager running around ten budget hotels selling on Booking.com and Agoda. Timings and policies are settings, so change them for your property.

## Settings

```yaml
check_in_time: "12:00"            # your hotel's guaranteed check-in time; check it first
first_call_before_check_in: 1 hour   # e.g. call at 11:00 for a 12:00 check-in
second_call_after_check_in: 1 hour   # e.g. call again at 13:00 if a late guest still hasn't come
second_call_after_given_time: 30-60 minutes   # if the guest named an arrival time, call again this long after it
resell_channels: [booking, agoda, walk-in]
mark_no_show_after: 2 days        # OTAs may ask within 24 hours; this routine waits 2 days
month_end_sweep: true             # mark anything left over at month end, after complaints are sorted
```

## Step 1. Check your check-in time

Before anything else, check your hotel's guaranteed check-in time (for example 12:00). Every call in Step 2 is timed from it.

## Step 2. Call the guest and confirm

### First call: one hour before check-in

**One hour before check-in (11:00 for a 12:00 check-in), call the guest** (phone number from the booking; message through the OTA chat if there is no number).

- Ask whether they are still coming and when they will arrive.
- Listen for an emergency (illness, accident, family emergency, cancelled transport).
- Keep the call short and polite. You are finding out, not arguing.

Write down: time of call, whether the guest answered, the reason they gave, and what you told them.

Call script: `references/call-and-message-scripts.md`.

### Confirm: late or not coming

What the guest says on the call decides the next step:

- **Guest says they are not coming:** confirm it with them, then go on to Step 3.
- **Guest says they are coming but will be late:** note the arrival time they give and hold the room. Do not resell it.
- **No answer, or not sure:** try again (call, then OTA message), and hold the room for now.

**If the guest gave a later arrival time** (for example, at 11:00 they say they'll come around 17:00): if they haven't arrived by then, wait 30 minutes to 1 hour after that time (17:30 to 18:00), then call again. Ask whether anything has happened, and whether they still want the room held or would rather cancel.

**If the guest gave no time and still hasn't arrived after check-in time (12:00):** one hour after it (13:00), call again for a second confirmation check. Ask whether anything has happened on their side, and whether they still want you to hold the room or would rather cancel.

- **They still want the room:** keep holding it, with the new time noted.
- **They cancel, say they're not coming, or still can't be reached:** confirm the no-show and go on to Step 3.

Only a confirmed no-show goes on to the next steps.

## Step 3. Apply your policy

| Booking type | What you tell the guest |
|---|---|
| **Non-refundable** | The booking was non-refundable, so you cannot refund the advance. Say it plainly and kindly. |
| **Free cancellation / pay at hotel** | No money was taken; the booking is closed as a no-show under the OTA's rules. |
| **Guest has a real emergency** | Your policy still decides. *(Suggestion: on a non-refundable booking you may choose a goodwill gesture, such as moving the dates or a partial refund, especially for repeat guests. Decide this as the owner, not on the phone in the moment.)* |

What happens next, usually:

- Most guests accept it.
- Some complain to Booking.com or Agoda, or ask the OTA for a refund. When that happens, the OTA will contact you. Reply with the facts from your call notes and your stated policy.

## Step 4. Resell the room

An empty room earns nothing. Once you know the guest is not coming:

1. Open the room again on Booking.com and Agoda for that night.
2. If a walk-in or direct guest asks for the same kind of room, sell it to them.
3. Price it with your usual rate rules. Never go below your lowest price, even late at night.

*(Suggestion: if the guest did not answer and might still turn up late, keep one similar room free or know where you would move them before you resell. A guest who arrives to find their prepaid room sold is a much bigger complaint than a no-show.)*

## Step 5. Mark the no-show

- Booking.com and Agoda let you report a no-show in the extranet. Booking.com usually asks for it within about 24 hours.
- This routine waits **2 days** before marking, so that late arrivals, guest calls and OTA questions come in first.
- Some no-shows are marked **at the end of the month**, after any complaint or refund request is sorted out.

*(Suggestion: check each OTA's own deadline in your extranet. If a no-show is not reported in time, the booking may be treated as a stay and you may be charged commission on it. Put a month-end reminder in your calendar so none slip through.)*

## Step 6. Keep a no-show log *(suggestion)*

One line per no-show: date, OTA, booking reference, booking type (non-refundable or not), called (yes / no answer), reason given, refund decision, room resold (yes / no, price), marked in extranet (date).

Over a few months this shows which channel and which booking types produce the most no-shows, which helps when you set your cancellation policy.

## Output format

When asked to handle a no-show, answer with:

1. What to do right now (usually: call the guest), with the script.
2. The policy answer for this booking type, in the words to say to the guest.
3. Whether and where to resell the room tonight, and at what price.
4. When to mark it, with the date.

## Pitfalls

- Marking the no-show before calling the guest.
- Treating a late guest as a no-show without confirming first.
- Promising a refund on a non-refundable booking during the call, before the owner decides.
- Reselling before you know the guest is not coming, with no backup room.
- Forgetting to mark it at all, so the OTA bills commission. *(Suggestion.)*
