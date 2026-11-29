# Vajb Sign plugin

Skills and commands for the Vajb Sign connector (https://vajbsign.com/mcp),
a Swedish service for signing finished PDF documents.

## What it does

- **send-for-signature**: prepares an envelope, shows an approval card, takes
  the PDF in an upload card in the chat and sends only after the user has
  confirmed every recipient.
- **follow-up**: reports who has signed, sends reminders, corrects addresses,
  revokes envelopes, discards drafts and fetches or verifies signed files.
- **watch-dates**: saves dates the user wants to be reminded of, such as a
  notice date or an end date.

Commands: `/vajb-sign:send`, `/vajb-sign:status`, `/vajb-sign:watch`.

## What it does not do

Vajb Sign does not write, change or review contract text and gives no legal
advice. The skills accept finished documents only.

## Data

The plugin stores nothing itself. Tool calls go to the user's own Vajb Sign
account through the connector, after sign-in with OAuth. Privacy policy:
https://vajbsign.com/en/privacy

## Requirements

A Vajb Sign account. A free account covers all tools except team workspaces.

## License

Apache-2.0, see `LICENSE`. Copyright 2026 Vibe Studios AB.

The license covers the files in this plugin. It does not grant the right to
use the name Vajb Sign or its logo, as section 6 of the license states, and
it does not cover the Vajb Sign service itself.
