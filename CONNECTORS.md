# Connectors

## How tool references work

Plugin files use `~~category` as a placeholder for whatever tool the user
connects in that category. The skills describe that step by category rather
than by product, so they work with any connector of that kind.

The Vajb Sign connector itself is fixed: every signing step goes through
https://vajbsign.com/mcp.

## Connectors for this plugin

| Category      | Placeholder       | Options                                  |
| ------------- | ----------------- | ---------------------------------------- |
| Cloud storage | `~~cloud storage` | Google Drive, OneDrive, Dropbox, Box     |

The cloud storage connector is optional. It is only used when the user wants
a signed file saved to their own storage after everyone has signed.
