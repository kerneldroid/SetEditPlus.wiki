## Find an entry

Select **System**, **Secure**, or **Global**. Search matches keys, values, and table names in the current view. Use **Favorites** to show starred entries. Its count reflects the entries in the current tab. Use the **Modified** filter to show tracked changes in the selected table. The **Modified** tab brings tracked changes from all three tables together, including deletions.

## Add, edit, or delete

| Action | Where to find it |
| --- | --- |
| Edit an existing entry | Tap the entry, update **Value**, and select **Save Changes**. |
| Add an entry | Open the table where the entry belongs, then tap **+**. Enter the **Key** and **Value**, and select **Add Setting**. An existing key in that table is updated. |
| Delete an entry | Open the entry, select **Delete**, and confirm. |
| Pin an entry | Tap its star. Use **Favorites** to find it later. |

In version 2.1.1, the add sheet also includes a **Target Table** selector.

The editor identifies the value type and offers presets for supported keys. It validates some values before saving. Android can still reject a change, and stored values can behave differently across devices.

## Restore a change

In **Modified**, press and hold an entry, then select **Restore**. You can also tap a deleted entry to open the restore prompt or use **Revert to Stock** in the edit sheet for other tracked entries. Here, **stock** means the value recorded by SetEdit+ before the change. If the entry did not exist at that point, restoring it removes it.

Use **Modified → Restore All** to roll back the entire tracked list. The app reports how many entries were restored. If only some entries succeed, the app can clear the tracked list even though some Android values remain changed. Export a [JSON snapshot](https://github.com/kerneldroid/SetEditPlus/wiki/Snapshots-and-Scripts) before a bulk restore and verify any important values afterward.
