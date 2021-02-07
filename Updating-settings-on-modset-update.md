## Why

Mods can change their CBA settings between releases - add new, remove old, rename existing or even change the data type associated with a setting (ie. `0` to `false`). If we don't update our enforced settings, our values will simply be **silently discarded** and mod defaults will be used instead. As such, it's critical that we always update the settings to match current mod versions.

## How

When performing any mod update that could introduce CBA setting changes (eg. virtually every mod update except for custom hotfixes), do:

1. Clone the current `cba-settings-lock` repository (or update existing)
2. Start up the game using the old modset
3. Go into Editor, place any soldier unit, start singleplayer preview*
4. Hit Escape --> OPTIONS --> ADDON OPTIONS
5. Switch to SERVER, optionally SAVE your current settings as ie. "mine"
6. Press IMPORT and Copy/paste the contents of `cba_settings.sqf` from your cloned repository into the textbox, hit OK
7. Press EXPORT, make sure the top-right "Show default values" checkbox is enabled, copy/paste the contents back to `cba_settings.sqf`, overwriting anything that was in the file
8. Check that your git tooling (Github Desktop or other) shows no changes
   * If any changes are shown, this indicates problems, ie.
      1. Typo was made while making manual changes to `cba_settings.sqf`
      1. Invalid setting value was specified while making manual changes
      1. Settings were not updated after a previous mod update
      1. etc.
   * Resolve the change according to your best judgement, **commit and push it now, separately from later changes**
   * After the commit, do the copy/pasting to-and-from game (steps 2-7) again, verify that no changes show anymore
9. Update the modset to new mod versions
10. Start the game with the new modset, perform steps 3-7 again
11. Check your git tooling for changes to the CBA settings - if there are no changes, skip to step 15 .. else continue
12. Commit and push the new settings now, **do not make any changes** even if the new settings are wrong - it is important to log (in history) what the defaults were
13. Make changes to the new settings per your best judgement (to retain old/existing mod behavior, set sensible values for new settings)
14. Commit your changes and push them to github
15. Optionally restore your old client-side settings by LOADing "mine" (or whatever you named it)

---

\* Do not just use the Editor-based settings, some mods add settings only when the game actually starts.