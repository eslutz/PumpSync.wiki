# Architecture

## Direct-to-Tandem sync

On iPhone and iPad, PumpSync signs in to the account’s regional Tandem service and downloads pump logs in an ephemeral session.
Each import and source inspection requests logs for one pump assignment, the one with the most recent activity.
If a replacement falls within the requested window, the earlier pump’s logs are outside that request. A longer history range cannot add a second assignment.
A valid upload time can establish the order when the event date is unavailable.
The app stops and asks the person to check Tandem Source if the latest activity has no assignment ID, several assignments tie for the latest timestamp, or a damaged date prevents it from deciding which pump is current.
A single identifiable pump needs no comparison.
The app accepts only a complete HTTP 200 response to each report request. Pending and partial responses leave the previous sync window available for retry, even when the body contains a valid empty list.
It interprets pump-local timestamps using the requested time zone, respects explicit numeric offsets and imports a basal interval only when its end is known within the requested window.
It converts delivered boluses, completed basal intervals and linked carbohydrates on the device.
Source inspection uses the same downloads and conversion without submitting samples or advancing sync history. Sync and inspection both require a confirmed concentration for the current account. Confirming it in Settings allows inspection before granting Apple Health write access. The first import still requires write access and an explicit start.

The preview keeps the time zone used for the download. On clock-change days, GMT offsets distinguish repeated local times. Intervals that cross midnight show both dates. A temporary network failure leaves the previous preview, load time and time zone visible. A successful refresh uses the new request’s time zone. If Tandem rejects the sign-in or denies access, the preview is cleared.

## Import safeguards

The first import waits for the person to choose a history range and start it.
PumpSync limits each download to 14 elapsed days. It rejects impossible timestamps and conflicting event sequences. A basal interval can begin before the selected range if it ends within the range.

PumpSync stops before any Health writes if an interval crosses a reported change with an unreadable rate or identity.
If a change has no usable time, the app cannot rule it out for any completed interval in that report.
Conflicting rates at the same instant can end the previous interval, but the app cannot use either rate for the next interval.
When the import would depend on one of these uncertain intervals, the whole attempt fails and the same window remains available for retry.

A delivery with an unreadable amount, identity or timestamp stops the import if it could fall inside the selected range. A recorded zero amount is valid.
A carbohydrate request can match a completion only if the request has already occurred.
If a damaged request could affect the match, PumpSync stops instead of reusing an earlier carbohydrate amount. A newer valid request can resolve a damaged request with a known earlier time. A request without a usable time can still affect any completion with a matching ID.
If the same bolus ID has multiple requests at the latest eligible instant, their carbohydrate amounts must agree. Otherwise the import stops before writing to Health.
Equivalent repeats produce a single carbohydrate record. A later distinct request supersedes the earlier requests for that ID.

Manual sync, app-open catch-up and background refresh share one import operation.
PumpSync captures the account and insulin concentration and checks that the operation, account and required write permissions are still valid before submitting samples to HealthKit.
It requests no Health read types. New samples retain the event-derived identifiers and sync version. Insulin samples include the delivery reason. PumpSync keeps the assignment, event list and original report fields out of additional Health metadata. Existing Health records stay unchanged.
The device records keyed hashes of confirmed imports to help avoid duplicates, including writes that finish after the person disconnects. Pruning protects all hashes from the maximum download window, including those from earlier batches.
For new imports, keyed hashes bind a record to its pump assignment, type and original measurements. When a device changes time zone, the UTC timestamps in a basal identifier can change. PumpSync also checks the pump event that began the interval. The same event, amount and duration count as a duplicate even under the shifted identifier.
A different source for the same identifier or a change to the reported amount, unit or duration stops the batch. Changing the concentration in Settings does not alter the original measurements.
Older hashes still prevent exact repeats. They cannot establish the event or measurements of an earlier basal interval if the identifier changes.
When that history is present, a missing device key, a failed key check or a malformed hash stops new writes. PumpSync preserves the local history for recovery.

## Protected settings and history

The app registers for background refresh before reading the Keychain. A foreground launch and a background wake share the same check of local settings.
A separate device-only Keychain key protects the concentration, account review status, sync metadata, active checkpoint, attempt history and app event log.
The app verifies previously protected records before migrating any remaining preferences. If it cannot verify them, it pauses syncing and offers recovery without clearing the stored records.

A different account starts setup with its own history and concentration confirmation.
If a saved concentration has no recorded account owner, PumpSync keeps the preference on disk but leaves every concentration unselected. The review requirement survives relaunch until the person confirms a choice or disconnects.
A previous successful sync cannot substitute for a missing concentration.
Diagnostics and exports filter account-specific sync events to the current account.
When iOS requests the share data, PumpSync checks the selection again and cancels the transfer if any entries are no longer available.

After the first successful import, PumpSync requests background refresh for the validated account. Disconnecting cancels the pending request. A temporary Keychain lockout preserves the schedule.
Automatic sync waits an hour after the last successful import.
Manual sync bypasses that local window.
While PumpSync is running, sign-in, source inspection and sync share retry deadlines from Tandem for the same account and region.
After relaunch, sync and inspection still honor a deadline saved by a previous sync for the current account.
See [Features and Modes](Features-and-Modes) for timing and history.

Internal acceptance covers a fresh installation, an upgrade, repeated imports, and physical-device background delivery.
The release record distinguishes fixture coverage from live verification.
