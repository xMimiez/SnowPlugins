# ValidUser

**Install URL:** <https://xmimiez.github.io/SnowPlugins/mime.validuser/manifest.json>

Automatically resolve unknown mentions and replace @Unknown User.

## Network

Uses Discord's authenticated HTTP client to fetch `/users/<id>` from `discord.com`
when an unknown user is mentioned or you request a lookup. No third-party hosts.

Lookups are deduplicated and spaced at least 1.2 seconds apart. Failed lookups
cool down for at least one minute to avoid repeatedly requesting deleted or
unavailable users. Disabling the plugin cancels queued lookups.
