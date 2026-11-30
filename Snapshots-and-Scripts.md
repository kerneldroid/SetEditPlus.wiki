Double-tap the **SetEdit+** title at the top of the editor to open **Snapshots & Tools**. Use **Back** to return to the editor. In version 2.1.1, use the import/export icon in the toolbar instead. Its tabs are **Export & Script** and **Import & Restore**, and the import buttons are **Load Snapshot JSON File** and **Apply Snapshot in Batch**.

## Export a snapshot

In **Export**, select **Save JSON** to create a file or **Copy JSON** to copy it to the clipboard. A snapshot contains the app's tracked changes, recorded values for rollback, and favorites. It covers the entries that SetEdit+ tracks. Keep a copy outside the app if you plan to clear its data or reset its preferences.

## Import a snapshot

1. Open **Import**.
2. Select **Open JSON file** or paste the JSON into the text field.
3. Check the preview counts for settings and favorites. Review the JSON itself if you need to check exact keys and values.
4. Select **Apply snapshot**. The app attempts the recorded writes and deletions with the current access method, then merges imported favorites with your existing ones.
5. Review the reported number of applied settings and verify important values in their tables. A batch can apply partially, and the **Modified** list can include imported records whose writes failed.

When moving a snapshot between devices or Android builds, review whether the keys and values apply to the destination. Imported records also carry their original rollback values from the source device.

## Export a shell script

In **Export**, use **Save .sh** or **Copy .sh**. The script contains Android `settings put` and `settings delete` commands for tracked changes. Review the commands before running the script in an Android shell with the required permissions. Use JSON if you also need favorites and rollback values.
