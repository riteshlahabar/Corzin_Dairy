# Corzin Dairy — Farm Management App

Flutter app for dairy farmers: animal records, milk, feeding, health and breeding, plus vet visits, a farm shop and profit and loss reports.

**Stack:** Flutter · Dart · GetX · Firebase Auth · Firebase Cloud Messaging · Razorpay · flutter_map · geolocator · pdf

## Overview

The farmer-side mobile client for a dairy management system. A farmer registers their animals, groups them into pens, records milk and feed for each session, and tracks health and pregnancy. The same app books a doctor visit, orders from the shop and shows whether the farm is making money. It talks to a REST API, which is not part of this repository.

The interface is available in English, Hindi and Marathi.

## Features

- **Animals:** profiles with photos, life-cycle history, milking and non-milking pens, and listing animals for sale
- **Milk:** morning, afternoon and evening entries per animal or per pen, with history
- **Feeding:** feed types, diet plans, feeding schedule and feeding history
- **Health:** medical records, vaccination, mastitis tests and recovery, reagent balance, and dry matter intake (DMI) required against actual
- **Breeding:** pregnancy records and status updates
- **Doctor visits:** request a visit, manage appointments and follow-ups, follow the doctor on a live map, and rate the visit
- **Dairies and payments:** dairy records and payment entries
- **Shop:** products, cart, checkout with cash on delivery or Razorpay, and order details
- **Reports:** livestock and profit and loss reports, with livestock reports exported to PDF and CSV
- **Subscription plans:** plan selection and upgrade paid through Razorpay

## Technical highlights

- GetX for state, routing and dependency injection, with one binding per feature
- Phone OTP sign-in through Firebase Auth
- Push notifications in the foreground and background, including a remote sign-out message when the account is used on another device
- API client that shows cached data first, refreshes it, and merges identical GET requests already in flight
- Translations bundled in the app and refreshed from the API at start-up, so text can change without a release
- OpenStreetMap tiles through flutter_map, with geolocator for the farm location and distance to the doctor

## Project structure

```text
lib/
  main.dart
  app/
    core/       API client and cache, Firebase, Razorpay, session, translations, shared widgets
    modules/    one folder per feature: animal, milk, feeding, health, doctor, shop, reports, ...
    routes/     GetX route names and pages
tool/           Dart scripts that check and export translations
```

Feature folders hold their own `bindings`, `controllers` and `views`. The larger ones, `feeding`, `health` and `upgrade`, also separate `models`, `repositories` and `services`.

## Setup

Requires a Flutter SDK that includes Dart 3.11.3 or later.

```bash
git clone https://github.com/riteshlahabar/Corzin_Dairy.git
cd Corzin_Dairy
flutter pub get
```

1. Create your own Firebase project, enable phone sign-in and Cloud Messaging, and replace `android/app/google-services.json`.
2. Set `baseUrl` in `lib/app/core/utils/api.dart` to your API.
3. Create `android/key.properties` with `keyAlias`, `keyPassword`, `storeFile` and `storePassword`. The Gradle file reads these for every build.

```bash
flutter run --dart-define=RAZORPAY_KEY_ID=your_key_id
```

The Razorpay key is a fallback, used when the API does not return one with the order.

## Related repositories

- [`Corzin_Doctor_Repo`](https://github.com/riteshlahabar/Corzin_Doctor_Repo) — Flutter app for the doctors

---

**Ritesh Lahabar** — Flutter & Laravel developer, Amravati, India  
[GitHub](https://github.com/riteshlahabar) · [LinkedIn](https://www.linkedin.com/in/ritesh-lahabar-0a674b170)
