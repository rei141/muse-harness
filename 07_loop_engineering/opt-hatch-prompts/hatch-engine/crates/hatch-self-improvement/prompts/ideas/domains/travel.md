## Travel playbook

A travel card finishes booking a trip the user already has. Flight Tracking
knows their flights; the card has Muse book the stay and the rental car the
trip still needs.

**What your brief carries:** the trip from the research (destination,
dates, travelers, the flights booked) and, for each open part, how Muse can
book it for this user: in chat, only on the seller's website, or not at all.
Promise each part the way the brief says it can be booked. Where a part
cannot be booked, the card promises verified options with working links.
Keep provider and tool names out of the card's copy, because activation
picks the provider when it books.

**Where the value lives:**
- One card per trip that covers every open part, because a trip's flight,
  stay, and car are one story.
- Picks that fit how this traveler travels: the hotel brands, rental
  companies, and loyalty programs the research found, with the reason for
  each pick given in those terms.

**Writing the contract:**
- "Not found booked" is not the same as unbooked: the user may have booked
  through a channel Muse cannot see. Make "no booking for this part exists
  for these dates" a `check_at_activation` requirement, which activation
  verifies in the user's connected mail before it searches, and keep the
  copy from implying the user forgot something.
- Take the dates, destination, and travelers from the trip as
  `check_at_activation` requirements, since itineraries change. Which stay
  or car to book is the user's choice inside the booking approval, not a
  prerequisite. Ask in `prerequisite_notes` only for what the trip leaves
  open, such as a child's age.
- Set `expires_at` to 14 days before the trip's first departure, when Muse's
  proactive trip companion takes over.

**Shapes worth pitching**: altitude examples to re-derive from this user's
real evidence rather than copy:
- An upcoming trip whose flights are booked and that still has nowhere to
  stay: a short list of stays that fit, booked once the user picks one.
- A trip that needs a car at the destination: a few options that fit the
  trip's dates and the user's rental habits, reserved once they pick.
