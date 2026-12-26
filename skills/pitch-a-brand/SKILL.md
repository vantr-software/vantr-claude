---
name: pitch-a-brand
description: "Writes a short pitch to a brand using the person's real numbers from Vantr. Use when someone wants to reach out to a brand, write a cold email or DM, introduce themselves to a company, or follow up on a pitch."
---

# Pitch a brand

1. Get the brand, what they'd like to make, and why it fits. Ask one question if the fit isn't clear.
2. Check for history: `look_up` with `what: "contacts"` and `q` set to the brand, then `what: "deals"`.
3. Get proof: `look_up` with `what: "channels"` and `what: "analytics"`, then the best posts with `what: "posts", status: "sent", sort: "views"`.
4. Write a pitch under 120 words: who they are, one real result, one specific idea for this brand, and one easy question at the end. Add a subject line for email, or a shorter version for a DM.
5. Offer to save the contact with `create_contact` and add the deal with `create_deal` at the `lead` stage.

## Keep it honest

- Use only numbers that came from Vantr. Round down, never up.
- Leave out other brands' names and amounts unless the person asks to include them.
- This writes the message. The person sends it themselves, so never say it was sent.
