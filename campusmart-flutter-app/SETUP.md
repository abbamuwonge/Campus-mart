# CampusMart Flutter App Setup Guide

This guide explains how to set up, run, and test the CampusMart Flutter application from the source code.

The Flutter application is built from the CampusMart Mobile Prototype. Every screen follows the prototype's layout, dark theme, orange colour, text, six bottom navigation tabs (Home, Saved, Sell, Orders, Inbox, Account), sign-in page, and create-account page.

The original prototype demo data has been replaced with real data from the CampusMart FastAPI backend.

## 1. Project Structure

The Flutter application is located inside `campusmart-flutter-app/` in the main CampusMart repository.

The main application structure is:

```text
campusmart-flutter-app/
│
├── lib/
│   ├── main.dart
│   ├── config.dart
│   ├── theme.dart
│   │
│   ├── models/
│   │   └── user, category, item, order, conversation, message
│   │
│   ├── services/
│   │   └── api_client and authentication, category, item,
│   │       favorite, order, message and user services
│   │
│   ├── providers/
│   │   └── auth_provider, nav_provider, catalog_provider
│   │
│   ├── screens/
│   │   └── splash, authentication, home, favourites,
│   │       item_details, post_item, orders, messages and profile
│   │
│   ├── widgets/
│   │   └── reusable headers, navigation, product cards,
│   │       chips, buttons, inputs, panels and toast messages
│   │
│   └── utils/
│       └── validators and formatting utilities
│
├── test/
│   └── validators_test.dart
│
├── android/
├── web/
├── pubspec.yaml
├── setup.md
└── README.md
```

### Main application files

| File or folder | Purpose |
|---|---|
| `main.dart` | Application entry point and AuthGate (splash, sign-in or marketplace). |
| `config.dart` | API address configuration using `API_BASE_URL`. |
| `theme.dart` | Application colours, themes and input styles. |
| `models/` | Data models for users, items, orders, messages and other records. |
| `services/` | Handles HTTP requests to the FastAPI backend. |
| `providers/` | Manages authentication, navigation and marketplace data. |
| `screens/` | Contains the application's screens. |
| `widgets/` | Reusable interface components. |
| `utils/` | Validation and formatting utilities. |
| `test/` | Flutter application tests. |

## 2. Requirements

Before running the application, make sure you have installed:

- Flutter SDK.
- Dart SDK (included with Flutter).
- Visual Studio Code or Android Studio.
- Android SDK and platform tools.
- Git.
- A physical Android phone or Android emulator for testing.

Check that Flutter is properly installed:

```powershell
flutter doctor
```

Resolve any important issues reported by Flutter Doctor before continuing.

## 3. Open and Prepare the Flutter Project

The Flutter application is already included in this repository. You do not need to create another Flutter project.

From the main repository folder, open the Flutter project:

```powershell
cd campusmart-flutter-app
```

Install the project dependencies:

```powershell
flutter pub get
```

The application uses the following main packages:

- `http` – communicates with the FastAPI backend.
- `provider` – manages application state.
- `flutter_secure_storage` – securely stores authentication information.
- `image_picker` – allows users to select photos for their listings.

If any of these packages are missing from the project, install them using:

```powershell
flutter pub add http provider flutter_secure_storage image_picker
```

**Important:** Work with the existing `campusmart-flutter-app/` directory. Do not create another `app/` folder or replace the existing Flutter project.

## 4. Start the Backend

The Flutter application requires the FastAPI backend to handle authentication, marketplace listings, categories, favourites, orders, and messages.

Open a separate terminal from the main repository folder and start the backend:

```powershell
cd backend
```

Activate your Python virtual environment if you have already created one:

```powershell
.\venv\Scripts\Activate.ps1
```

Start the FastAPI server:

```powershell
py -m uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

The local API address is:

```text
http://127.0.0.1:8000
```

The interactive API documentation is available at:

```text
http://127.0.0.1:8000/docs
```

Keep the backend terminal running while testing the Flutter application.

The local development backend uses SQLite.

## 5. Android Configuration (Once)

Before running the application on Android, configure internet access.

Open:

```text
campusmart-flutter-app/android/app/src/main/AndroidManifest.xml
```

Add the internet permission above the `<application>` tag:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
```

Inside the `<application>` tag, add:

```xml
android:usesCleartextTraffic="true"
```

This allows the development application to communicate with the local HTTP backend.

For example:

```xml
<application
    android:label="CampusMart"
    android:usesCleartextTraffic="true">
```

Do not replace the other existing attributes in your application tag. Add the setting to the existing tag.

### Minimum Android SDK

If the build reports a `minSdkVersion` error, open:

```text
campusmart-flutter-app/android/app/build.gradle.kts
```

Find the `defaultConfig` section and set:

```kotlin
minSdk = 23
```

Only change this if the build requires it.

## 6. Run the Application on an Android Phone

There are two main ways to connect a physical Android phone to your local backend.

### Option A: USB connection (recommended)

Connect your Android phone to the computer using a USB cable.

Enable USB debugging on the phone and allow the computer when the USB debugging permission appears.

Check that Flutter detects the phone:

```powershell
flutter devices
```

Open another terminal and run:

```powershell
& "$env:LOCALAPPDATA\Android\Sdk\platform-tools\adb.exe" reverse tcp:8000 tcp:8000
```

This forwards the phone's requests to the backend running on your computer.

Now open the Flutter project:

```powershell
cd campusmart-flutter-app
```

Run the application:

```powershell
flutter run --dart-define=API_BASE_URL=http://127.0.0.1:8000
```

The phone can now communicate with the local FastAPI backend through the USB connection.

If you disconnect the phone or restart the connection, you may need to run the `adb reverse` command again.

### Option B: Same Wi-Fi connection

If you do not want to use a USB cable:

1. Connect your phone and computer to the same Wi-Fi network.
2. Find your computer's IPv4 address.
3. Make sure Windows Firewall allows connections to port `8000`.
4. Start the backend with the host set to `0.0.0.0`.
5. Run the Flutter application using your computer's IPv4 address.

Example:

```powershell
cd campusmart-flutter-app

flutter run --dart-define=API_BASE_URL=http://192.168.1.10:8000
```

Replace `192.168.1.10` with your computer's actual IPv4 address.

### Android Emulator

For an Android emulator, use:

```powershell
cd campusmart-flutter-app

flutter run --dart-define=API_BASE_URL=http://10.0.2.2:8000
```

The address `10.0.2.2` allows the Android emulator to reach the computer's local backend.

**Important:** The API address depends on the testing device. Use the correct address for USB, Wi-Fi or emulator testing.

## 7. API Connection and Error Messages

The application communicates with the FastAPI backend through the API address configured using:

```text
--dart-define=API_BASE_URL=...
```

When a request fails, the actual reason is printed in the Flutter terminal.

For example:

```text
API request to ... failed: ...
```

Check the following when the application cannot connect:

- The FastAPI backend is running.
- The API address is correct.
- The phone and computer are connected properly.
- The required port is accessible.
- The Android USB reverse connection is active when using USB.

## 8. What to Test

After starting the backend and launching the Flutter application, test the following features.

### Account registration and login

1. Open the application.
2. Create an account using your name, email, university, phone number and password.
3. Use a valid phone number, for example `0771234567`.
4. Use a password containing at least eight characters.
5. Sign in using the account you created.

### Selling an item

1. Open the Sell tab.
2. Enter the item details.
3. Select a category from the available backend categories.
4. Add a photo.
5. Publish the item.
6. Confirm that it appears on the Home screen.

### Saved items

1. Open the Home screen.
2. Find an item published by another user.
3. Tap the Save option.
4. Open the Saved tab.
5. Confirm that the item appears there.

### Messaging

1. Open an item published by another user.
2. Open the messaging option.
3. Send a message to the seller.
4. Sign in as the seller and check the Inbox.
5. Confirm that the conversation and messages are displayed correctly.

### Orders and requests

1. Sign in as a buyer.
2. Find an item published by another account.
3. Request to buy the item.
4. Sign in as the seller.
5. Open Orders and find the incoming request.
6. Accept the request.
7. Mark the order as completed.
8. Confirm that the order status changes correctly.

### Listing management

Test the seller's ability to:

- Edit a listing.
- Mark a listing as sold.
- Delete a listing.
- Accept or reject purchase requests.
- Complete accepted orders.

### Error handling

1. Stop the FastAPI backend.
2. Open the Flutter application.
3. Pull down to refresh the Home screen.
4. Confirm that a clear error message and Retry option appear.

## 9. What Differs from the Original Prototype, and Why

The application follows the original CampusMart Mobile Prototype in terms of layout, colours, spacing, text and screen structure.

The following changes were made to connect the application to the actual backend and support real marketplace operations.

- **Registration:** Users must provide a phone number and a password of at least eight characters because these are required by the backend.
- **Selling:** Users must select a category provided by the backend.
- **Publishing items:** Listings are saved through the backend rather than stored as demo data.
- **Photos:** Users can upload a real photo. The backend stores one photo per item.
- **Orders:** Users can manage purchase requests, accept or reject requests, cancel requests, complete orders, edit listings, mark items as sold and delete listings.
- **Categories:** Category chips and the Sell category list come from the backend. The backend provides nine categories instead of the prototype's six.
- **Category emojis:** Items display their category emoji when no photo is available.
- **Messaging:** Chat bubbles are displayed according to the actual sender instead of alternating as they did in the prototype. Open conversations refresh every five seconds.
- **Navigation icons:** Material icons replace text symbols in the bottom navigation bar to provide consistent display across phones.
- **Messages:** Text that referred to demo functionality has been updated to reflect actual application functionality.

## 10. Local Development and Distributed APK

CampusMart has two ways of running. It is important to understand the difference.

### Local development version

When working with the Flutter source code, the application can connect to the locally running FastAPI backend.

The local development setup uses:

- Flutter application running on your phone or emulator.
- FastAPI backend running on your computer.
- SQLite database for local development.
- Local photo uploads stored by the backend.

This setup is intended for development, debugging and testing.

### Distributed APK

The already distributed CampusMart APK connects to the deployed FastAPI backend hosted on Render.

The production setup uses:

- Flutter Android application (APK).
- FastAPI backend hosted on Render.
- PostgreSQL database hosted on Supabase.

Users installing the distributed APK do not need to install Python, Flutter, FastAPI or PostgreSQL on their phones or computers.

They only need an internet connection to use the application.

**Important:** Do not confuse the local development configuration with the production configuration. When building a new APK, make sure the API address points to the intended backend environment.

## 11. Running Tests

To run the Flutter tests, open a terminal inside `campusmart-flutter-app/`:

```powershell
flutter test
```

To check whether the Flutter project has any dependency or configuration issues, run:

```powershell
flutter doctor
```

## 12. Troubleshooting

### Backend connection failed

- Confirm that the FastAPI server is running.
- Check that the API address is correct.
- For USB testing, run the `adb reverse` command again.
- For Wi-Fi testing, confirm that both devices are connected to the same network.
- Check Windows Firewall settings.

### Missing packages or dependencies

Run:

```powershell
flutter pub get
```

### Flutter device not detected

Run:

```powershell
flutter devices
```

Check the USB cable, USB debugging settings and device permissions.

### Android build errors

Try:

```powershell
flutter clean
flutter pub get
flutter run
```

If the error mentions the minimum Android SDK version, check the `minSdk` setting in `android/app/build.gradle.kts`.

### API documentation not opening

Make sure the backend is running, then visit:

```text
http://127.0.0.1:8000/docs
```

### Application does not load images

Check that the backend is running, the image upload succeeded, and the image URL uses the correct backend address.

## 13. Stopping the Application

To stop the Flutter application, press:

```text
q
```

or use `CTRL + C` in the terminal.

To stop the FastAPI backend, press:

```text
CTRL + C
```

in the backend terminal.

---

**CampusMart – Student Marketplace Application**

Flutter frontend | FastAPI backend | SQLite local development | PostgreSQL production database