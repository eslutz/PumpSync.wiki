# Getting Started

Setup runs on the Sync tab in four steps, shown across the top of each setup screen.

1. **Connect Tandem.** Open PumpSync and tap **Get started**. Sign in with your Tandem Source email and password and tap **Connect**. PumpSync tries one Tandem region first based on your device settings. If Tandem rejects your sign-in, PumpSync can try the other region with the same email and password.
2. **Apple Health.** Tap **Continue** to open the system permission sheet. Choose **Insulin Delivery**, **Carbohydrates**, or both. PumpSync never reads Apple Health data. If access is off, tap **Open Apple Health** and follow the steps shown in PumpSync. Return to PumpSync and tap **Check again** if the prompt is still visible.
3. **Confirm insulin.** Choose the concentration in your pump (U-100, U-200 or U-500). Choosing U-200 or U-500 asks you to confirm, because every insulin amount saved to Apple Health is multiplied by 2 or 5. Tap **Continue**. PumpSync does not start the first import until the concentration is confirmed. You can change it later under **Settings → Insulin concentration**, which applies to future imports only.
4. **Choose history.** Choose how far back the first import goes (**Start from now**, **Past 2 days**, **Past 7 days** or **Past 14 days**) and tap **Start first import**. Verify representative insulin and carbohydrate records in Apple Health.

To review an earlier step, tap its name. At larger text sizes, tap the step number to show the available steps. The screen that introduces the Apple Health permission sheet has a single **Continue** action.

Setup suggests U-100. **Settings → Insulin concentration** shows **Not set** until you tap **Continue** in step 3 or choose a concentration in Settings after connecting Tandem. If you later return to step 3, PumpSync saves an accepted revision immediately, even if you jump directly to step 4. You still choose when to start the first import.

When the conversion multiplies insulin amounts, step 4 shows the factor that will apply to every insulin record in the selected range. Verify the concentration for the entire range before importing. Check your pump’s instructions for compatible insulin.

Reopening PumpSync before you tap **Start first import** keeps your history choice and waits for you to start.
Switching accounts or disconnecting clears the concentration confirmation and resets the history choice to **Start from now**.
Updating a password for the same account keeps these settings.
If your concentration is missing after a sync, unreadable or unlinked to your account, choose it again on Sync or under **Settings → Insulin concentration**.
Sync and source inspection wait for a valid choice.
If you see **Saved data unavailable**, unlock your device and tap **Check again**. Keep the app installed while you contact [PumpSync support](https://pumpsync.ericslutz.dev/support/) if the message persists.

After setup, review individual attempts on Sync. Change how far back the list goes with **Show history for**, on Sync or in Settings.

See [Features and Modes](Features-and-Modes) for the automatic sync window.
