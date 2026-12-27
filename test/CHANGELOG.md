# Farshore development changelog

## Checkpoint 20

[Play the test build](./) · [Play the stable game](../)

This test build has its own saves and settings. Progress in the stable game stays separate. This checkpoint covers save management in the existing opening.

- **16** · Normal campaigns now show three autosaves and a scrollable manual history. Each save shows its date, time and reached progress. The save button, menu and Q create a new manual save.
- **17** · Export identifies the current campaign. Import checks the file and destination, then offers a new manual save or a confirmed replacement.
- **18** · Tested denied writes and full browser storage. The game reported the failure, kept previous saves and allowed an export.
- **19** · Verified switching among three campaigns and loading an earlier decision without changing the saved histories.
- **20** · Added support for named interaction points. A separate test verified that a dialogue edit preserved the resume position.

Private Chromium checks covered keyboard, pointer, emulated portrait touch and a history with 225 manual saves in one campaign. Browser storage capacity still applies. Windows Zen and physical mobile devices remain unverified.

The game and all of its assets are bundled in `index.html`. Build SHA-256 is `9a340882d7af6196fcf053a8519554cb87202d7f955a79335b2ffd23df35fed7`.
