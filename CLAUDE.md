# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

`emirates_id_scanner` is a Flutter package for scanning and extracting data from Emirates ID cards using Google ML Kit's text recognition capabilities. The package provides a camera overlay UI for capturing ID images and OCR-based data extraction.

## Package Information

- **Package Name**: emirates_id_scanner
- **Version**: 0.0.6
- **Type**: Flutter package (not a standalone app)
- **Homepage**: https://github.com/OsamaAlhalabi/eid_scanner

## Development Commands

### Testing
```bash
flutter test
```

### Build/Validation
```bash
# Run static analysis
flutter analyze

# Format code
dart format lib/ test/

# Check for outdated dependencies
flutter pub outdated
```

### Package Development
```bash
# Get dependencies
flutter pub get

# Run example (if implementing one)
cd example && flutter run
```

## Architecture

### Core Components

**1. EIDScanner (`lib/eid_scanner/eid_scanner.dart`)**
- Main scanning engine that processes images using Google ML Kit
- `scanEmirateID()`: Extracts data from front of Emirates ID
- `validatedEidBackFace()`: Validates back face of Emirates ID
- Uses regex patterns to identify and extract:
  - ID number (format: XXX-XXXX-XXXXXXX-X)
  - Dates (format: DD/MM/YYYY)
  - Name (extracted from "Name:" label)
  - Nationality (extracted from "Nationality" label)
  - Sex (extracted from "Sex:" label, M/F)
- Validates ID authenticity by checking for text markers: "resident identity card" or "UNITED ARAB EMIRATES"

**2. EmirateIdModel (`lib/eid_scanner/emirate_id_model.dart`)**
- Data model representing extracted Emirates ID information
- Fields: name, number, issueDate, expiryDate, dateOfBirth, nationality, sex

**3. CameraOverlay (`lib/camera_overlay/camera_overlay.dart`)**
- Provides camera preview with customizable overlay guide
- Handles image capture and automatic cropping
- Features:
  - Camera initialization and control via `CameraController`
  - Floating action buttons for capture and back navigation
  - Callback `onCapture(XFile)` returns cropped image
  - Uses `cropImage()` utility to crop captured image to overlay dimensions

**4. OverlayModel & CardOverlay (`lib/camera_overlay/overlay_model.dart`)**
- Defines overlay shape parameters
- `CardOverlay.byFormat()`: Returns overlay configured for Emirates ID aspect ratio (1.42) with corner radius (0.057)
- Properties: `ratio`, `cornerRadius`, `orientation`

**5. Utils (`lib/camera_overlay/utils.dart`)**
- `cropImage()`: Crops captured image based on overlay model dimensions
- Centers crop area and saves to application documents directory

**6. OverlayShape (`lib/camera_overlay/overlay_shape.dart`)**
- Renders the visual overlay guide on camera preview
- Calculates padding and dimensions based on screen orientation and overlay model

### Data Flow

1. User opens `CameraOverlay` widget with desired camera and overlay model
2. Camera preview displays with centered overlay guide
3. User captures image via FAB → triggers `takePicture()`
4. Image is cropped using `cropImage()` based on overlay dimensions
5. Cropped image passed to `onCapture()` callback
6. Consumer calls `EIDScanner.scanEmirateID()` with cropped image
7. Scanner uses ML Kit to recognize text and extract structured data
8. Returns `EmirateIdModel` with extracted fields

## Platform Requirements

### iOS
- **Minimum deployment target: iOS 15.5** (Required by Google ML Kit 0.15.0+)
- Xcode 15.3.0+ required
- Swift 5
- ML Kit does NOT support 32-bit architectures (exclude armv7)
- Required Podfile configuration:
  - Set `platform :ios, '15.5'`
  - Exclude armv7 architecture
  - Set IPHONEOS_DEPLOYMENT_TARGET to 15.5+
- Required Info.plist keys:
  - `NSCameraUsageDescription`
  - `NSMicrophoneUsageDescription`

### Android
- minSdkVersion: 21
- targetSdkVersion: 35
- compileSdkVersion: 35

## Key Dependencies

- `google_mlkit_text_recognition: ^0.15.0` - OCR text recognition
- `camera: ^0.11.2` - Camera access and control
- `image: ^4.5.4` - Image processing and cropping
- `intl: ^0.20.2` - Date parsing and formatting
- `path_provider: ^2.1.5` - File system access

## Important Notes

- Only supports Latin character recognition by default
- ID validation requires specific text markers in Arabic or English
- Date sorting assumes DD/MM/YYYY format
- ID number must match format: XXX-XXXX-XXXXXXX-X (15 digits with dashes)
- Back face validation requires "issuing place" or "card number" text plus 7+ consecutive digits
