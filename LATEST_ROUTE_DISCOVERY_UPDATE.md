# Latest route and discovery update

## Route selection
- Tapping a numbered itinerary stop now switches to the street-map view automatically.
- The selected stop displays the walking leg from the immediately previous stop (for example, stop 3 shows stop 2 to stop 3).
- Previously loaded legs are reused from the in-memory route cache; new legs are fetched from the pedestrian routing services.
- The route summary shows the actual routed walking distance and estimated walking time when a route is returned.

## Nearby discovery
- Added a third public Overpass endpoint as a fallback.
- Added an identifying User-Agent header.
- Respects a bounded Retry-After delay after HTTP 429/503 responses and adds a short pause between category searches.
- Discovery cache keys use a broader coordinate cell so saved results can be reused for nearby starting attractions.
- When OpenStreetMap returns HTTP 429, the screen now explains that the search was rate-limited instead of incorrectly saying there are no named places.

## Important limitations
- Public Overpass servers can still rate-limit or become unavailable. This update reduces request bursts and adds fallbacks, but cannot guarantee live data when all public servers reject requests.
- No fake restaurant, restroom, viewpoint, or transit entries are added. If a source is unavailable and there is no saved cache, the app reports that the search is temporarily unavailable.
- Walking routes require a successful response from one of the public pedestrian-routing services.
- This source package has not been compiled with Flutter in this environment. Run Codemagic to verify the Android build.
