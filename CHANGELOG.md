## 1.18.1

### Features

- Offline Payments, with support for USDT on Ethereum and Arbitrum
- Tap to Send (Android): tap two phones together from the Receive screen to open Send
- Backups: Android wallet backups can now be restored on iOS
- Inbox for announcements
- Basic iPhone Duo support, with fixed layouts for Receive, Send and bottom sheets

### Improvements

- Faster app startup
- Convert (BTC ↔︎ Spark): stronger Spark → BTC safety checks, more reliable reconciliation of on-chain deposits into Spark, and BTC conversion available in more cases; long-running Spark conversions now perform better
- Convert: the receive option is now pre-filled when only one BTC on-chain ↔︎ Spark route is available, and pre-filled amounts are recalculated when you change the source asset
- Settings: backup reminders now name your cloud provider and highlight the action
- Updated back and close buttons across the app

### Fixes

- Convert: BTC ↔︎ Spark history no longer shows duplicate rows; on-chain BTC → Spark transaction details now match the design, with Bitcoin deposit rows merged
- Convert: corrected Max spendable amounts on Spark and in on-device BTC ↔︎ Spark quotes; only pairs a provider can route are offered (unsupported USDT/BTC pairs removed); fixed Max auto-refresh and stale Spark balances
- Convert: Added Li.Fi as new additional provider
- Convert: more accurate fee and balance calculations for Ethereum reserves and Solana USDT0 fees (Kora); floating-rate MoonPay quotes are now marked as estimates instead of 1:1; fixed the approximate (≈) symbol display
- Backups: restoring from iCloud and Google Drive is more reliable, with automatic retries; fixed restoring Android backups; Google Drive now appears as an additional backup option, with accurate backup status; store builds use the production iCloud (CloudKit) environment
- Stability and privacy: fixed a launch crash on iOS 16–17 and an Android crash on the Inbox error state; the Inbox unread count no longer refetches repeatedly during errors; requests without authentication no longer trigger 403 errors; email addresses and backup file names are now redacted from HTTP logs
- Layout and styling fixes: toggles, deposit address QR code and token chip, and Android refresh indicator theme; removed a gray band behind the Continue button on Android; better keyboard scrolling on email onboarding screens at increased zoom
- Other fixes: suggestion chips in Send now keep the SATS unit; Buy’s currency selector shows full currency codes; fixed state handling in the secret phrase grid; transaction list timers are cleared when you leave the screen


## 1.17.0

### Features

- Sign up and sign in with Apple or Google on iOS, and with Google on Android
- Convert: convert between Bitcoin and Spark

### Improvements

- Unified loading buttons, close and back buttons, and the floating action bar across the app
- Deposits now have a transaction details view
- Security: the app now shows a warning when running on a jailbroken or rooted device
- Buy: providers now load faster
- Localization: iOS permission prompts are now translated
- Send: removed the gray band behind the Continue button on Android
- Basic compatibility fixes for iPhone Duo devices

### Fixes

- Convert: fixed the Providers sheet reappearing after going back with no way to close it; the provider logo no longer flashes when clearing an amount
- Deposit and verification screens: fixed quotes without a payment link, support links and accidental double-tap navigation; selecting Tether Wallet now replaces the QR screen instead of stacking Receive screens
- Verification code (OTP) screen: fixed copy; the Continue button now stays visible above the keyboard
- Transaction history: gasless Solana fee legs and disabled or hidden transaction types are no longer shown
- Spark: balance now updates right after receiving a transfer
- Logging out now locks the wallet safely even while another wallet operation is running, and exits onboarding screens cleanly
- Notifications: device notification settings now open on the first tap, and notifications turn on automatically once allowed
- Layout and styling fixes: Welcome screen alignment and layout at different screen zoom levels; scrolling, text alignment and background colors on deposit and verification screens; Convert picker close buttons and selected rows now match the design

## 1.16.0

### Features

- Inbox - receive updates and information in the app
- Convert: convert between Solana and EVM networks

### Improvements

- Convert: simpler source picker that skips the single-asset step, shows one row per network, and tags the selected and last-used networks
- Convert: currency balances in the picker now only include networks you can select
- Convert: when no provider accepts an amount, the minimum amount is now named, with an estimated minimum shown as a fallback; updated minimum amount copy
- Solana: addresses are now re-checked and fees refetched right before sending
- Localization: network names in unnamed contact address labels and the minute unit in Convert arrival times are now translated
- Transaction history: detection of the first incoming transaction no longer refetches on every history update

### Fixes

- Convert: conversions are now marked as Failed when the network fee is rejected as below the minimum
- Convert: Max spendable amount now stays in sync with the source token amount; Continue button and price countdown stay visible on short screens
- Solana: USDT and USD amounts in transaction history are now rounded consistently
- Verification code (OTP) screen: Continue button no longer overlaps the resend text when the keyboard opens; added missing space between text and timer
- Increased screen zoom: “Request new amount” button and onboarding username field are no longer hidden; backgrounds now redraw at the correct scale
- Layout and styling fixes: Receive header pill, chips and address row on small screens; hidden balance mask now matches the visible decimal format
- Android: text underlines now use the font’s own thickness and position (including the OTP resend link); Log Out button in Settings stays clear of the navigation bar
- iOS: fixed a crash when tapping “Save to Photos” (long-press menu in web views disabled)


## 1.15.0

### New Features

- Support USDT on Solana
- Android: 32-bit architecture support

### Improvements

- Convert: dynamic Max support; payout transaction ID now shown in Convert details once a conversion completes
- Convert: updated minimum amount copy and a clear message when a network fee is rejected as too low
- Unified buttons (now with loading states) and loaders across the app; updated verification code (OTP) screen
- Transaction history now refreshes from the first page instead of reloading all loaded pages
- Buy and address sheet actions are now disabled while offline
- Home: ongoing transaction banner now appears above the offline banner; updated spacing between the action bar and offline banner
- Improved Portfolio balance donut animation timing on slower Android devices
- Localization: currency names in the Buy currency dropdown are now translated; updated translations
- Upgraded platform libraries

### Fixes

- Convert: paymaster pre-check now only accounts for the source-chain gas charged on top
- Convert: Max now re-quotes on every tap instead of replaying cached quotes, and the Max spendable amount stays in sync with the source token amount
- Conversions with an unconfirmed submit now show as “in progress” in history and the ongoing banner
- A dropped submit response (eth_sendUserOperation) is now treated as an unknown outcome instead of a failure
- Step panels in animated step bottom sheets now stay mounted when transitions end


## 1.13.0

### Feature

- QR code scanning for address-only QR codes

### Improvements

- Button press feedback
- Spark amounts now note that Lightning routing fees are included
- Redesigned high-fee info bottom sheet with clearer copy; new low-fee info bottom sheet for Convert
- Updated Convert processing UX
- Contacts: name field auto-focused when creating a contact; loading overlay while recent transactions load
- Destructive buttons updated to match the design system; updated credit card icons
- Analytics tracking now starts immediately once enabled in Privacy settings
- Localization: added missing translations (incl. provider row badge label), consistent formatting of suggested amounts, updated translations

### Fixes

- App language now syncs when returning to foreground after a device language change
- Fixed numbers losing their last digit on Android
- Digit grouping for Portuguese and Turkish now starts at 5 digits
- Dates in provider support emails now use the app language
- Fixed bottom sheets closing unexpectedly when the soft keyboard opens
- Fixed Convert validations; unsupported networks now handled gracefully
- Layout and styling fixes: holding card alignment, Send picker close button, themed status icons, banner shadows, verification sheet

## 1.12.0

### Feature

- Portuguese and Turkish localization
- Quick Send/Receive actions from Portfolio
- Pay Spar Market QR codes with Bitcoin over Spark
- 3rd-party triggered Sends
- Convert USDt across chains for selected countries

### Improvements

- Android stability: reduced ANR risk on low-memory devices
- Route restrictions: Open CryptoPay in-store payments can no longer select TRON;
- Improved balance-based suggestions in Send
- Home: consolidated loader for Buy actions; orchestrator sheets no longer collide with primary navigation flows
- Cards no longer expanded by default; banner animation disabled when cards are closed
- Capped maximum font size on layout-sensitive screens
- Clearer error copy for minimum output amounts in Convert transaction details
- Removed the center marker from receive QR codes; updated credit card icon
- Logout button shown only when social login is enabled

### Fixes

- Fixed the virtual keyboard overlapping the insufficient-funds bottom sheet
- Fixed excess trailing zeros on token and fiat amounts caused by rounding carry

## 1.11.0

### Feature

- Allow 3rd-party integrations to trigger Send via tether.me handles

### Improvements

- Localized "Today" and "Yesterday" headers in transaction history
- Display full handle instead of just username in Settings
- Animations for the Getting Started component and Outgoing Transaction banner
- Shortened receive-method labels in the Send bottom sheet
- Normalized fiat formatting: trims trailing zeros, shows up to 2 decimal places
- Added a Buy/Sell selector before the token wizard
- Consistent app-lock enforcement (moved to root layout)
- Blocked unauthorized incoming deep link navigation
- Updated translations

### Fixes

- Preserved keypad input mode on preemptive fee bumps
- Open CryptoPay insufficient-balance warning now covers all rails, not just BTC Spark
- Keypad now scales dynamically so Continue always clears the system bar
- Fixed Max Spendable on Bitcoin so tapping Max reaches the real wallet ceiling
- Bounded network fee quote requests to stop infinite loading on the amount screen
- Numeric keypad no longer slides down after the Send screen paints
- Bitcoin Max now quotes the real sweep fee instead of a nominal 500 sats when unfundable
- Fixed WebView rendering issues during Buy checkout
- Google Pay checkout now opens in Chrome and follows the provider's payment method
- Fixed incomplete Google Pay transactions stuck "In Progress"
- Centered the Balance bar vertically per design
- Fixed the backup bottom sheet appearing on every app launch
- Fixed animation desync causing a missing QR code and gap on Receive
- Fixed low z-index on bottom sheets
- Fixed random crash during background-to-foreground transitions
- Added missing navigation chevrons to currency and network rows


## 1.10.0

### Feature

- Pay for SPAR Mart (Swiss) over Lightning and EVM networks
- Notification settings
- Safer recovery phrase copy with automatic clipboard expiry 

### Improvements

- Fee transparency: clearer fee descriptions, split included/additional fees, more accurate network fee data, automatic retry on transient fee errors
- Offline warnings with network-dependent actions disabled
- More reliable balance/transaction sync and pending transaction display
- Animated transitions and shared component consistency across Buy, Send, Receive
- Localization and language-switching reliability; improved text wrapping for long titles
- Autocorrect and autocomplete disabled on iOS recovery phrase entry
- Improved transaction error tracking and production analytics

### Fixes

- Max Spendable double-reserving the network fee and miscalculating available funds
- Duplicate transactions on Buy retry; duplicate pending Buy entries with missing payment details
- Google Pay and MoonPay purchases appearing as received transactions
- Receive: wrong payment address after switching token, wrong amount in provider selection, screen breaking on rapid taps
- Send: crash on QR codes with very large amounts, stale receipts, missing insufficient-funds-for-fees error, fee info hidden behind the keypad
- Buy providers not refreshing after VPN or location changes
- Balance/transaction amount discrepancies, fees shown in the wrong currency, app state sync when switching users
- Decimal precision in English amount formatting, provider lists screens
- Layout fixes: iPhone 17 Pro Max, iPhone 17e, bottom sheet spacing, transaction date wrapping, Spanish "Tether" font rendering


## 1.9.0

### Feature

- Revamped Send/Receive flow with animated bottom sheets
- New global "Getting Started" onboarding component

### Improvements

- Transaction safety: pre-submission fee-fluctuation warnings, direct fee estimation, real-time error observability
- Screenshot protection on sensitive screens; disabled iOS autocorrect on sensitive data entry
- Improved localization/formatting
- Faster Buy checkout (cache handling, background polling, more stable balance architecture)
- Nav bar / bottom sheet UI refinements

### Fixes

- Ensure the fee amount warning displays accurately during transactions
- Correct the display of wallet aliases
- Contacts search screen behaves appropriately when there are no matches

## 1.8.2

### Fixes

- Config fix

## 1.8.1

### Feature

- Contacts: see your most recent transaction with a contact directly in their profile.

### Improvements

- Send: skips the currency and network steps when the recipient's address already determines them.
- Send: amounts now default to crypto for BOLT11 and EIP-681 invoices.
- Contacts: cleaner add and edit contact screens, with automatic capitalization of address names.
- Underlying platform updates for a more stable app.

## 1.7.0

### Features

- Contacts: save and manage your addresses in a new address book
- New Portfolio screen with an animated breakdown of your holdings
- Choose BTC or Sats as your base unit in Currency & Units settings
- Recent contacts now appear directly in the send flow
- Transaction history now shows time alongside date
- Privacy Policy updates are now easier to review in-app

### Improvements

- Consistent app version display across all menus
- Updated translations and expanded language support

### Fixes

- Fixed an issue where Android biometric lock could become unresponsive
- Added an error message when a QR code fails to scan
- Fixed the "amount too small" warning not displaying correctly
- Fixed currency icons not loading properly
 
## 1.6.0

### :calling: Easier Payments
- Receive assets using EIP-681 payment links, including support for USDT, XAUT and USAT.
- Added a convenient Paste button when entering a recipient address.
- Receive optional in-app notifications when a new version of the app is available.

### :sparkles: Improved Experience
- Added a Back option when selecting a network in Send flow.
- Updated terminology throughout the app for greater clarity.
- Improved offline behavior during the send flow.
- Better support for smaller screen sizes.

### :bug: Fixes
- Fixed various UI issues, including keyboard overlap, text truncation, and visual rendering.
- Improved Face ID, marketing consent, and App Tracking Transparency handling on iOS.
- Fixed the fee warning accuracy during transactions.
- Resolved an issue that could incorrectly restart onboarding

### :zap: General Improvements
- Performance, stability, and reliability enhancements across the app.

## 1.5.0

### 🇨🇭 Swiss Franc Support
- Added support for Swiss Franc (CHF) as a preferred reference currency.

### :closed_lock_with_key: Improved Permissions Experience
- Enhanced Face ID and tracking permission prompts to provide a smoother and clearer onboarding experience.
 
## 1.4.0

### :zap: Lightning Payments
- Send and receive Bitcoin using Lightning Network BOLT11 invoices and LNURL
- Create Lightning invoices with a specific requested amount

### :money_with_wings: Better Transactions
- More accurate fee estimation before sending
- Improved transaction history and fee visibility
- Better handling of transactions affected by fee changes

### :lock: Improved Safety
- Warnings when sending funds to your own address, username, or UMA

### :sparkles: Experience Improvements
- Haptic feedback added throughout the app
- Faster and more consistent loading experience
- Improved onboarding, settings, and overall app responsiveness
- Clearer error messages and improved accessibility support

### :earth_africa: Localization
- Localized onboarding and login emails
- Improved language and localization handling

### :bug: Fixes
- Fixed backup status inconsistencies
- Fixed transaction history display issues
- Fixed Lightning invoice display issues
- Fixed offline send handling
- Fixed large text and accessibility-related layout issues
- Various stability, performance, and UI improvements

## 1.3.0

### Features

- Tron network (beta): Send and receive USDt on the Tron network at one of the most competive fees for Tron
- Ongoing transactions banner: A new home screen banner keeps in-progress transactions visible at a glance.
- Full Spanish experience: Spanish-language users now have a fully localized journey through the app.

### Improvements

- Revamped Receive flow: Completely  fresh new look for the receive flow and tether.me as the default address option.
- Backup reminders: New prompts guide users to make conscious backup decisions on their wallet
- Easier copying: Larger tap targets on transaction details and a satisfying checkmark animation when copying a transaction ID.
- Responsive text & layout: Dynamic font scaling and improved UI alignment across all screen sizes.

### Fixes

- Fixed date localization, including the iOS date picker respecting the active app language
- Various translation fixes across toasts, transaction statuses, and the privacy statement
- Fixed countdown timers being clipped on smaller screens

## 1.2.0

### Features

- Spanish language support (Beta)
- Live transaction status updates after sending
- Email autocomplete during onboarding

### Improvements

- Better small-screen support
- Multiple UI and stability improvements throughout the app
- Upgraded core platform dependencies and infrastructure to continue improving performance, reliability, and development velocity
- Added optional opt-in marketing analytics to help us improve the app and measure the effectiveness of our marketing efforts

### Fixes

- Fixed transaction fee refresh issues on Android


## 1.1.1

- Fixing bugs

## 1.1.0

- Fixing bugs
- Tether.me as default Receive screen
- Clicking on Notifications open tx details screen
