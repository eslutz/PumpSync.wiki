# Architecture

## Direct-to-Tandem sync

On iPhone and iPad, PumpSync signs in to the account’s regional Tandem service and downloads pump logs in an ephemeral session.
PumpSync uses the assignment with the most recent activity. If different assignments tie for the latest timestamp or none of them has a usable timestamp, the app stops and asks the person to check Tandem Source. A single assignment needs no tie-breaker.
The app accepts only a complete HTTP 200 response to each report request. Pending and partial responses leave the previous sync window available for retry, even when the body contains a valid empty list.
It interprets pump-local timestamps using the requested time zone, respects explicit numeric offsets and imports a basal interval only when its end is known within the requested window.
It converts delivered boluses, completed basal intervals and linked carbohydrates on the device.
Source inspection uses the same downloads and conversion without submitting samples or advancing sync history.

## Import safeguards

The first import waits for the person to choose a history range and start it.
PumpSync limits each download to 14 elapsed days. It rejects impossible timestamps and conflicting event sequences. A basal interval can begin before the selected range if it ends within the range.
If a reported basal change has a known time but an unreadable rate or identity, PumpSync rejects any import that would extend a rate across that change. The next attempt can retry the same window.
Manual sync, app-open catch-up and background refresh share one import operation.
PumpSync captures the account and insulin concentration and checks that the operation, account and required write permissions are still valid before submitting samples to HealthKit.
It requests no Health read types.
The device records keyed hashes of confirmed imports to help avoid duplicates, including writes that finish after the person disconnects.
When that history is present, a missing device key or malformed hash stops new writes. PumpSync preserves the local history for recovery.
A different account starts setup with its own history and concentration confirmation.
If a saved concentration has no recorded account owner, PumpSync keeps the preference on disk but leaves every concentration unselected. The review requirement survives relaunch until the person confirms a choice or disconnects.
Diagnostics and exports filter account-specific sync events to the current account.

After the first successful import, PumpSync requests background refresh for the validated account. Disconnecting cancels the pending request. A temporary Keychain lockout preserves the schedule.
Automatic sync waits an hour after the last successful import.
Manual sync bypasses that local window.
Both honor retry deadlines from Tandem.
See [Features and Modes](Features-and-Modes) for timing and history.

Internal acceptance covers a fresh installation, an upgrade, repeated imports, and physical-device background delivery.
The release record distinguishes fixture coverage from live verification.
