SetEditPlus lets you view and edit Android's `System`, `Secure`, and `Global` settings tables. The app appears as **SetEdit+** on your device.

## Get started

1. Download the APK from [SetEditPlus Releases](https://github.com/kerneldroid/SetEditPlus/releases/latest) and install it on Android 8.0 (API 26) or later.
2. Open **SetEdit+** and choose an access method.
   - **Shizuku** — Start the service, then choose **Shizuku** in SetEdit+ and approve its access request. If you use Nightzuku, follow the [Nightzuku setup guide](https://github.com/kerneldroid/Nightzuku/wiki/Getting-Started) and select **Shizuku** in SetEdit+.
   - **Root** — On an already rooted device, choose **Root** and approve SetEdit+ in your root manager.
3. Choose **System**, **Secure**, or **Global**. Search for an entry, then open it to inspect its current value.

To change the access method later, open **Settings → Switch Access Mode** in SetEdit+.

## User guide

- [Edit and restore settings](https://github.com/kerneldroid/SetEditPlus/wiki/Editing-Settings) — Find entries, save changes, and restore recorded values.
- [Snapshots and scripts](https://github.com/kerneldroid/SetEditPlus/wiki/Snapshots-and-Scripts) — Back up recorded changes and favorites, import JSON, or export a shell script.
- [Autostart and recovery](https://github.com/kerneldroid/SetEditPlus/wiki/Autostart-and-Recovery) — Reapply recorded changes on boot and recover from a failed restore.

## If access fails

- **Shizuku is not running.** Start the service in your manager, then select **Shizuku** again in SetEdit+. Check the manager's authorized apps if the service is running but SetEdit+ cannot connect.
- **Root access not detected.** Check whether your root manager granted SetEdit+ superuser access, then try **Root** again.
- **A write or delete fails.** Check the table, key, and value. Android or the device vendor can restrict individual entries. Pull down to refresh the table and check the current value before retrying.
