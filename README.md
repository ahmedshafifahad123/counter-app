# Counter App

A simple and elegant Flutter counter application that demonstrates the use of local data persistence and asset management.

## Features

- Persistent Storage: Uses `shared_preferences` to save the counter value so it remains the same 
  even after closing and reopening the app.
- Counter Operations: Support for incrementing (+), decrementing (-), and resetting the counter.
- **Asset Integration**: Displays a custom logo image from the local assets.
- **Clean UI**: Built with Flutter's Material Design components.

## Getting Started

### Prerequisites

- Flutter SDK (>= 3.0.0)
- Dart SDK (>= 3.0.0 < 4.0.0)

### screenshots
![home screen](screenshots/homeScreen.jpg)
![increasing value](screenshots/increasingValue.jpg)
![decreasing value](screenshots/decreasingValue.jpg)

### Installation

1.  **Clone the repository**:
    git clone https://github.com/ahmedshafifahad123/counter-app.git

## Dependencies

- [shared_preferences](https://pub.dev/packages/shared_preferences): ^2.3.5
- [cupertino_icons](https://pub.dev/packages/cupertino_icons): ^1.0.8
