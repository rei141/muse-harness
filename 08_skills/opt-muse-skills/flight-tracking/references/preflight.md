<!-- preflight-brief-only:start -->
# Pre-flight notices

- The status job sends two notices before a flight the traveler takes, each once per journey: a check-in notice when check-in opens and a departure brief on the day of the flight. Copy the rules below into the job body, and read this file in a run only when one of them is due. A run sends a notice only after reading this file on that run; an empty or missing file means the feature is off, so the run skips the notice and records nothing. Skip both for a pickup, where the user is not the traveler.

- Record each notice in the state file's `notices` with a stable fingerprint, `checkin:<journey>` or `brief:<journey>`, and the time sent, and add one Tracking activity before sending it; a notice whose fingerprint is recorded is not sent again. When both notices are due on the same run, send only the brief, whose check-in line carries the link, and record both fingerprints. The alert rules stay as they are: an alert found in the same run goes first, and a brief replaces none of them.

## Check-in notice

- Check-in opens 24 hours before departure for most airlines; use the airline's own window when the booking or an airline email names one. On the first run after it opens, send one notice with the airline's online check-in page (from the confirmation email, otherwise `browser_search`), a reminder that the confirmation code is in the traveler's email, and what to settle at check-in: seats, bags, and for an international flight the passport details the airline asks for.

- Skip the notice when the state file or an airline email shows the traveler already checked in, when the booking email said online check-in is unavailable and sends the traveler to the airport counter, or when online check-in has closed: the airline's own cutoff when known, otherwise 90 minutes before departure. Record the reason under `notices` so later runs stay quiet.

## Departure brief

- Send one brief for a journey's first leg, on the first run inside its window: 07:00 to 09:00 at the origin on the departure day, or 18:00 to 21:00 the evening before when departure is before 11:00. When monitoring starts after the window, send it on the first run that is still 90 minutes or more before departure, and skip it closer than that.

- A brief that names the gate sets the leg's `last_notified.departure_gate` in the state file, since the user has now heard it; a brief that leaves the gate out sets nothing.

- Gather, in this order: the flight's live status, terminal and gate from the run's flight read; the destination's weather around arrival time, from `browser_search` with the `weather` vertical for the destination city and arrival date, otherwise `airport-weather DEST forecast`; and the origin's and destination's delays with `airport-delays`, plus a connection airport's when there is one.

- Present the brief as one `widget.create_agenda_widget` card, written like the rest of the conversation in the user's language (the labels below are English examples): the title `<Origin city> to <Destination city>`, the departure day as `period`, one summary line on the overall picture, and these items with their icons. `Flight` (icon `flight`): scheduled and estimated departure, terminal and gate. `Weather in <destination>` (icon `weather`): conditions, high and low around arrival. `Pack` (icon `shopping`): two or three items the forecast calls for. `Check-in` (icon `ticket`): done, or still open. `Airports` (icon `warning` when a delay is reported, otherwise `place`): delays at either end, or no delays reported. Card text carries no links, so put the check-in link, when check-in is still open, in the short message beside the card, and add to that message only what needs a decision.

- Keep the brief to what the forecast and the status show. Leave out a fact you could not read, and say so only when the gap matters, such as no forecast found. Documents, visas and entry rules are the traveler's to check; the brief does not guess them.
<!-- preflight-brief-only:end -->
