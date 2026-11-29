# Decisions

- **Data model:** one SQLite row per link keyed by short code, because lookups are a single indexed read and it needs no server.
- **Short codes:** 7 random base62 characters with retry on collision, because sequential IDs let anyone enumerate every link.
- **Redirects:** 302 instead of 301, because browsers cache 301s permanently and links could never be changed or retired.
- **Click counts:** atomic `clicks = clicks + 1` in the redirect query, because separate read-then-write loses counts when visits arrive together.
