## Reapply changes after boot

Open **Settings → Autostart Configuration** to enable Autostart. It is off by default. When enabled, SetEdit+ attempts to reapply the entries in **Modified** after Android reports boot completion or after the app is updated.

The saved access method must be available at that point. With **Shizuku**, the service must be running and SetEdit+ must already be authorized. Autostart waits briefly for the service. If it is unavailable, SetEdit+ skips that attempt. Start the service before checking the values in SetEdit+.

## Bootloop Safe-Guard

**Bootloop Safe-Guard** is enabled by default. While Autostart is enabled, three consecutive boot events less than three minutes apart from one event to the next disable Autostart. Open SetEdit+ to see the notification. Review or restore the tracked changes before turning Autostart back on.

## Choose a recovery action

- **One setting changed unexpectedly.** Turn off Autostart if it was enabled, then use the restore action in **Modified**. Verify the current value after restoring it.
- **Several tracked changes need to be undone.** Export a [snapshot](https://github.com/kerneldroid/SetEditPlus/wiki/Snapshots-and-Scripts), then use **Modified → Restore All**. Check the reported result and refresh the affected tables.
- **You also want to reset app preferences.** Export a snapshot first, then use **Settings → Reset All to Stock**. This attempts to undo tracked changes and clears the app's preferences, including favorites, tracking history, and its selected access method. Verify any important values afterward, since the app clears its records even if a restore fails.
