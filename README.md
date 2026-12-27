# Stashd Plex plugin

This branch targets the [maintained PHP host](https://github.com/Lost-and-Fonds/stashd-core-php).
Its manifest and PHP SDK dependencies describe that plugin generation.
The [current Rust host](https://github.com/Lost-and-Fonds/stashd/blob/main/docs/acquisition-v020.md)
does not host external Broadcast plugins. Using this provider there requires
that host support, a compatible provider port and integration proof.

Plex Broadcast plugin for Stashd. It publishes eligible Vault video and
caption assets into a rebuildable Plex-compatible layout and can test, discover,
and refresh a configured Plex server.

Configure a Plex server connection, library, and API credential in Stashd. The
plugin uses the granted connection and credential; it does not access core
records or the Vault directly.

Production installation uses Stashd's OCI installer (`stashd:plugin-install
ghcr.io/lost-and-fonds/plex:<version>`). Composer is for local plugin
development only. Run `composer test`; application lifecycle coverage belongs
to the core integration suite.

## Release artifact

The OCI artifact contains this provider and its production dependencies; this provider declares no helpers.
