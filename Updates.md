SnipNation checks for updates from its official GitHub releases. Open the gallery to see the running version, the available version when one is found, and the date of the last successfully installed update once recorded. Downloading a package and checking for updates leave that date unchanged.

![Gallery footer with the current and available versions, an update-ready check mark, and the last installed date](https://raw.githubusercontent.com/philipthamm/SnipNation/readme-screenshots/gallery.png)

## Choose Stable or Beta

1. Open **Settings** from the gallery footer.
2. Select an **Update channel** and save.
3. Reopen the gallery to see the current update state.

| Channel | Which updates it can offer |
| --- | --- |
| **Stable** | Stable releases. Use this for regular use. Switching back from a Beta installation can offer the current Stable build. |
| **Beta** | Both beta and stable releases. SnipNation selects the newer applicable version, so a newer stable release can also be installed while you remain on Beta. |

See the [official release notes](https://github.com/philipthamm/SnipNation/releases) to find which changes are included. The screenshots in this guide show features from the current builds.

## Let SnipNation update automatically

Leave **Automatic updates** checked in Settings. SnipNation checks about every five minutes while running. When an update is downloaded, it waits until capture and editing are idle before applying the update and restarting. Close open editors when it is a good time to update. Finishing a gallery drag or closing a settings dialog can also allow the waiting update to proceed.

## Apply an update on your schedule

1. In **Settings**, clear **Automatic updates** and save.
2. Click the refresh icon in the gallery to check on demand. SnipNation can still check for and download updates in the background with automatic installation turned off.
3. When you see **Update ready**, click the footer check mark or choose **Restart to update** in the tray menu.
4. Reopen the gallery after restart and check the version.

## Understand the gallery status

| Status | Meaning |
| --- | --- |
| **Up to date** | A newer version for your channel was not found. |
| **Checking for updates…** | SnipNation is looking for a version on GitHub. |
| **Downloading update…** | An update is being prepared. |
| **Update ready** | The update is ready to apply. |
| **Automatic updates blocked** | Windows policy or permissions prevent the installed updater from running. |
| **Could not check for updates** or **Could not download update** | Retry the check when the network is available. If it persists, use the official release page or contact your administrator on a managed PC. |

If Windows blocks automatic updates, download the appropriate official installer only if your organization's policy permits it. See [Troubleshooting](https://github.com/philipthamm/SnipNation/wiki/Troubleshooting) for the blocked-update case.
