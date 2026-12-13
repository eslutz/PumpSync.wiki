# App Store and Privacy

Current App Store and TestFlight qualification follows the [direct beta acceptance instructions](https://github.com/eslutz/PumpSync/blob/main/Documentation/app-store/beta-acceptance.md). The [public Privacy Policy](https://pumpsync.ericslutz.dev/privacy/) and [deletion instructions](https://pumpsync.ericslutz.dev/privacy/data-deletion/) describe current behavior.

PumpSync is a one-time $2.99 purchase on the App Store. It connects directly to Tandem Source. Leave both App Store Server Notifications URLs blank. See the [App Store configuration guide](https://github.com/eslutz/PumpSync/blob/main/Documentation/app-store/README.md).

## App Privacy label

The [App Store privacy worksheet](https://github.com/eslutz/PumpSync/blob/main/Documentation/legal/app-store-privacy.md) is the canonical source for the App Store Connect **App Privacy** answers. The app has no PumpSync server, account, subscription, or in-app purchase, so it collects no health, credential, or usage data. The only declared category is diagnostics (crash, performance, and other diagnostic data) from support bundles that a user chooses to email. They are linked to the user through their email address, used only for app functionality, never used for tracking, and deleted when the support conversation ends. The label reads **Data Linked to You: Diagnostics**.

The app also ships a [privacy manifest](https://github.com/eslutz/PumpSync/blob/main/PumpSync/Resources/PrivacyInfo.xcprivacy) that declares the same diagnostics and its `UserDefaults` required-reason API use. Re-check the worksheet, the manifest, and the website policy together whenever networking, storage, diagnostics, or the support process change.
