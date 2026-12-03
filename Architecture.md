# Architecture

## Direct-to-Tandem sync

The iPhone uses the account’s regional Tandem service for sign-in and pump-log downloads. Swift converts delivered boluses, completed basal intervals, and linked carbohydrates into HealthKit samples. The app applies the selected concentration and Health write permissions, then records the identifiers of confirmed writes on the device. Manual sync, app-open catch-up, and iOS background refresh share one on-device import operation. Source inspection uses the same download and conversion code and is read-only.

Upgrades validate the saved account directly before enabling sync. The app scopes its sync history to the current account and retains device-level duplicate protection.

Current automatic sync waits an hour after the last successful import. Manual sync bypasses that local window. See [Features and Modes](Features-and-Modes) for timing and history.

Internal acceptance covers a fresh installation, an upgrade, repeated imports, and physical-device background delivery. The release record distinguishes fixture coverage from live verification.
