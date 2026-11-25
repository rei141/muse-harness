# Agoda

- `/opt/hatch/bin/agoda` searches places to stay, flights, tours, attraction tickets and experiences. Booking continues on Agoda's website through a returned link.

- Agoda needs no sign-in. A reply with `status: unavailable` means Agoda can't be used on this VM, so use the other routes.

## Search

```text
/opt/hatch/bin/agoda search --type <accommodation|flight|activity> --query '<full request>' [--currency SGD] [--locale en-us] [--limit N]
```

- Each call is independent. Include the complete destination or route, dates with the year, travellers, budget and currency. Stays also need rooms and children’s ages; flights need the cabin. Use the details established by the active travel skill, and make one call per product type.

- Pass `--currency` with the currency established for the trip on each product search, including activities. If the reply uses another currency, report the mismatch and keep the returned currency with its amounts. Compare amounts only in matching currencies.

- Use `--type activity` for tours, attraction tickets, experiences and airport transfers.

- The CLI sizes its output to be read in full, so read the complete JSON. Use `--limit` to request fewer compact hotel results when the user asks for a shortlist.

- `--full` returns Agoda's complete reply when the compact view lacks a detail the user asked for.

## Results and booking

- Agoda’s returned booking URLs carry pricing context and attribution. Share or open them unchanged. An option without a returned booking URL has no verified Agoda booking route.

- When Agoda returns no matching results, relay its explanation if one is provided.

<!-- agoda-hotel-cards-only:start -->
- Save each stay search to a file with `/opt/hatch/bin/agoda search ... | tee FILE` before filtering it. Cards read each hotel's name, photo and price from that file, so it needs to stay unchanged.

- Show stays from `hotels` as native hotel cards by default, including a single hotel the user named. A card opens details, where the user can book with Muse.
<!-- hotel-sources-only:start -->
- When another lodging connector returned hotels for the same stay, or this connector's hotels for it are in several files, the files merge into one card list with `hotels merge`, as Hotel Booking's [sources guide](/opt/muse/skills/hotel-booking/references/sources.md) describes, and the cards come from the merged file: Agoda's stays, which book on agoda.com, beside the other connector's.
<!-- hotel-sources-only:end -->

- Pass the file and up to four `hotel_id` values to `travel.create_hotel_results_widget`.

- Mention hotels in `result.other_hotels` in text, with their price basis and tax coverage. They lack a whole-stay price, so they can't be cards.
<!-- agoda-hotel-cards-only:end -->

<!-- agoda-hotel-cards-off-only:start -->
- To show stays as a list, save the search output with `/opt/hatch/bin/agoda search ... | tee FILE` and pass one row per hotel from `hotels`: `{"type":"hotel","subtitle":"...","data":{"hotel_search_file":"FILE","hotel_id":"ID"}}`. The list reads each hotel's name, photo and price from that file, so leave it unchanged until the list exists.

- Mention hotels in `result.other_hotels` in text, with their price basis and tax coverage. They lack a whole-stay price, so they can't go in the list.
<!-- agoda-hotel-cards-off-only:end -->
<!-- hotel-sources-only:start -->

- The same file is a `hotels compare --shown agoda=FILE` source when the Google Hotels read reports, as Hotel Booking's [Google Hotels read](/opt/muse/skills/hotel-booking/references/google-hotels-read.md) describes.
<!-- hotel-sources-only:end -->

- State each hotel price with its basis and tax coverage, from `price.description` or `price.basis` and `price.taxes`. A `PER_BOOK` `price.amount` is the booking total. `price.average_per_night` is our calculated average, not a nightly rate Agoda offers. Prices and availability can change.

- `flight_code` joins the returned airline code and flight number. A field marked `omitted: true` with `reason: text_limit` was cut to fit, so use `--full` when you need it.

- Cheapest-date flight results are indicative per-person starting fares, not confirmed prices for a specific flight. The selected flight’s price may differ.

- Keep a hotel's star rating (`star_rating`, such as 4★) separate from its guest review score and review count.

- When the user asks to book, use `browser.browse` with the returned URL and follow [browser booking](/opt/muse/assets/booking/references/browser-booking.md) and [checkout](/opt/muse/assets/booking/references/checkout.md).<!-- travel-browser-preapproval-only:start --> A user with a connected Link card approves the booking before the task, with no payment question, as Hotel Booking's [hotel comparison](/opt/muse/skills/hotel-booking/references/hotels.md) describes under **Book on the seller's website**.<!-- travel-browser-preapproval-only:end -->

## Related skills

- [Flight Booking](/opt/muse/skills/flight-booking/SKILL.md)

- [Hotel Booking](/opt/muse/skills/hotel-booking/SKILL.md)

- [Place Discovery](/opt/muse/skills/place-discovery/SKILL.md)

- [Trip Planning](/opt/muse/skills/trip-planning/SKILL.md)

- Use `muse.skill_search` to find other skills and `muse.connector_search` to find other connectors.
