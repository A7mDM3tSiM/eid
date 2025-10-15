# Emirates ID Scanner Example

This example app demonstrates how to use the `emirates_id_scanner` package to scan and extract data from Emirates ID cards.

## Features Demonstrated

- Camera preview with custom overlay guide
- Capturing and processing Emirates ID images
- Extracting structured data (name, ID number, dates, nationality, gender)
- Displaying scan results in a user-friendly format
- Error handling and user feedback

## Requirements

### iOS
- iOS 15.5 or later
- Physical device (camera required)
- Xcode 15.3.0 or newer

### Android
- Android SDK 21 or later (Android 5.0 Lollipop)
- Physical device or emulator with camera support

## Running the Example

1. Navigate to the example directory:
   ```bash
   cd example
   ```

2. Get dependencies:
   ```bash
   flutter pub get
   ```

3. Run the app on your connected device:
   ```bash
   flutter run
   ```

   Or run on a specific platform:
   ```bash
   # iOS
   flutter run -d ios

   # Android
   flutter run -d android
   ```

## Usage

1. Tap the "Scan Emirates ID" button on the home screen
2. Position an Emirates ID card within the overlay guide
3. Tap the camera button to capture the image
4. Wait for the OCR processing to complete
5. View the extracted information on the results screen

## Notes

- The app requires camera permissions to function
- Best results are achieved with:
  - Good lighting conditions
  - Clear, unobstructed view of the ID card
  - ID card positioned flat and within the overlay guide
- Only Latin character recognition is supported by default
- The scanner validates Emirates ID cards by checking for specific text markers
