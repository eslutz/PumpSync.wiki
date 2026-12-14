# Features and Modes

PumpSync is a one-time $2.99 purchase on the App Store. It supports US and European Tandem Source accounts. It requires a Tandem account and Apple Health write access for the data types you want to import. PumpSync requires no separate account, subscription, or server configuration.

## Sync and history

**Sync now** runs on demand, subject to Tandem’s availability and rate limits. After the first successful import, automatic sync can run when the app opens or when iOS grants a background refresh opportunity. It skips execution within one hour of the last successful sync. iOS controls background timing. The four-hour Apple Health freshness notice is independent of the sync window.

The **Open PumpSync** shortcut opens the app and requires this device to be unlocked. It takes no input and does not start a manual sync. After your first successful import, opening PumpSync this way follows the same automatic sync rules.

Sync history shows attempt results and triggers. Use the **History** menu on Sync or **Settings → Show history for** to choose 7, 14, or 30 days. The default is 7 days, and the app retains up to 30 days of local attempts. This setting controls the timeline display. The **Choose history** step in setup controls how far back the first import looks for pump records.

## Diagnostics

**Settings → Support and diagnostics** has read-only source inspection (**Inspect source data**), the app event log, iOS crash and performance reports, and **Share support bundle**.
When you resize the window or change the text size, Settings keeps the selected event or report open.
If you clear the log or lose access to that entry, PumpSync hides its details and prevents copying or sharing them.

Diagnostics stay on the device until you share them.
Sync details and counts in the log and support bundle are limited to the current account.
In the app event log, **Clear all** deletes retained events for all accounts on this device.
Performance reports have their own clear action.

The bundle is redacted and excludes the Tandem password, tokens, and pump records.
Review it before sending.
See the [Privacy Policy](https://pumpsync.ericslutz.dev/privacy/) for how emailed bundles are handled.
