# Farshore development changelog

## Step 50 · First playable review

[Play the test build](./) · [Play the stable game](../)

Start a new campaign to try the revised opening. Check your chosen name and portrait in the journal, then save and use Continue to see whether your choices and next objective are still clear. Some character movements still use temporary artwork.

If a save fails, the warning now stays available until you dismiss it or save successfully. Dismiss does not save progress. Try a manual save before leaving or loading another campaign.

**Earlier test saves** from a different story edition stay visible and protected. Use an empty campaign. If all three contain incompatible saves, try a separate browser profile instead of clearing your data. The stable game uses separate storage.

Test build SHA-256 is `312a6ed7ae2e3f6ad419e85ed114ebf21a6cf93fc3c51b001d395f63a7c31969`.

## Checkpoint 39 · Waves

[Play the test build](./) · [Play the stable game](../)

Waves now has a matching portrait, a standing pose when facing down in the field and a waiting pose in battle. If you already chose Waves, Continue shows the new artwork with your saved name and progress.

Other movements and battle actions still use the original sprites. Four appearance choices still have temporary previews. Older saves without a character profile keep their original appearance.

Build SHA-256 is `5bc7f03b0856612c0c3be150e494b1dbed7a4117979b1fafb8982587d35028e6`.

## Checkpoint 38

[Play the test build](./) · [Play the stable game](../)

New Game now saves your protagonist’s gender, name and appearance preset in the campaign you choose. Continue brings those choices back. You can still go back or cancel without changing any saves.

Starting over in an occupied campaign requires explicit confirmation. Cancel is selected by default. Existing saves without a character profile keep their original identity.

Some artwork is still temporary, and the current opening still uses its original dialogue.

Build SHA-256 is `b1ad713774148a3478dc34e009ac661040e5f60f81708c7859cb6f5e74f5e82e`.

## Checkpoint 37

[Play the test build](./) · [Play the stable game](../)

A saved Tousled profile now shows its portrait, matching idle sprite and chosen name together in battle. Turn prompts, enemy warnings and target selection use that name too. The party panel makes room for longer names on narrow screens.

New Game still previews your choices without saving them. We tested the new battle display with prepared profiles. Existing saves keep their original characters. Combat rules are unchanged.

Build SHA-256 is `f2d926d78316cdb6a88436a9319f6ae43e15943ccffb8d2522c987e6d9eebb3c`.

## Checkpoint 36

[Play the test build](./) · [Play the stable game](../)

The first male preset, Tousled, now shows its portrait in the appearance selector and confirmation. A saved Tousled profile uses the matching field character and portrait in profile-aware dialogue. The other five presets retain their temporary silhouettes.

New Game still previews your choices. The playable opening uses its original character and does not save these selections yet. Existing saves stay unchanged.

Build SHA-256 is `4efd4db8b8b85dd809c019bca83f39dd73c41a203333bcb29ef672dbcc9bca86`.

## Checkpoint 35

[Play the test build](./) · [Play the stable game](../)

The dialogue system can now use a custom name and the matching wording for either protagonist. Private samples passed with both profiles and older saves. Animated text reveals the full name together, including accented letters.

The playable opening still uses its original character. New Game selections remain previews and are not saved yet.

Build SHA-256 is `1286da5ad12e62abd5c8892bcfe743716310e252d91135f05fd6ccf059771d9c`.

## Checkpoint 34

[Play the test build](./) · [Play the stable game](../)

New Game now lets you enter a name with the keyboard or by touch, then choose from three appearance presets for the selected protagonist. The summary shows your name and selected silhouette. Back lets you edit your choices. Cancel leaves the campaign untouched.

The silhouettes are temporary previews. The current opening still uses its original character and does not save these choices.

Build SHA-256 is `10d36d7739fef6fbf20c18bed103c06b2e276b9b0a37272431fe1558a65bf145`.

## Checkpoint 32

[Play the test build](./) · [Play the stable game](../)

After choosing a campaign in New Game, you can select Male or Female and review your choice. Back lets you change it. The current opening still uses the original character and does not save this selection. Starting over in an occupied campaign still requires confirmation.

Campaign cards now show the name on the latest playable save when a character profile is present. The game explains why an imported name is invalid and clears the warning when you retry with a valid file. Older saves still work without conversion.

Build SHA-256 is `3dda676f775cfbae1031fb9ab7c0793a5816de7123989953ce3eb8b5abbf0bf2`.

## Checkpoint 30

[Play the test build](./) · [Play the stable game](../)

Save data can now retain a character’s gender, appearance preset and custom name within a campaign. Older saves still work without conversion. Character creation controls are coming later. The playable opening is unchanged.

Build SHA-256 is `b80f0d264c9feef3b9ae527ae5a7811edfe8e10954ac1c0e0e89a77fc2383b2b`.

## Checkpoint 28

[Play the test build](./) · [Play the stable game](../)

This checkpoint verifies the Step 25 build. The game files and playable opening are unchanged.

- An import that points to an unknown scene stops before it can replace a save. The earlier save and latest progress remain available.
- In a private test, two choices from the same save led to different later responses. Reloading each path restored its objective and journal. Revisiting the interaction gave no extra reward.

The test page keeps its own saves and settings. The stable game is unchanged.

## Checkpoint 25

[Play the test build](./) · [Play the stable game](../)

This build adds support for following a decision across saves. The checks use a private test interaction. The playable opening has no new scenes or dialogue.

- **22** · A later interaction can respond to the answer in the active save.
- **23** · A one-time reward and its completion flag are saved together. If the save fails, the player can retry without losing or duplicating the reward.
- **24** · The objective and main field marker can follow the saved answer, including after backtracking.
- **25** · The journal can show outcomes already known in the selected save. Loading an earlier save hides outcomes that have yet to happen.

The test page keeps its own saves and settings. The stable game is unchanged.

Build SHA-256 is `4c2488e25f216cba1f1b0722214106e8f394d1fd50cab270d995f3c58893d68e`.

## Checkpoint 21

[Play the test build](./) · [Play the stable game](../)

A named choice can now save the selected answer and its immediate reaction together. A private test tried both answers from the same earlier save. Each produced one autosave and kept its own result after reload and Continue, without repeating the reaction.

The test interaction stays outside the playable game. This update adds no campaign dialogue, trust changes or rewards. The test build continues to use separate saves and settings.

Build SHA-256 is `858990709736651c4da99a45ef42b44789902fa64e7028651041c959cf49b786`.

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
