# flutter_pocket

A lightweight Flutter web app designed to test installing a web application (PWA) on mobile devices via a direct link or QR code.

## Getting Started

This project is a simple experiment to explore **Flutter Web as an installable Progressive Web App (PWA)**.  
It can be deployed on a web server and installed on a mobile device directly from the browser.

### Run the project

Make sure Flutter is installed, then run:

```bash
flutter pub get
flutter run -d chrome
```

### Build for web

To generate the production web build:

```bash
flutter build web
```

The generated files will be located in:

```
build/web
```

You can deploy this folder on any web hosting platform such as **Firebase Hosting, Netlify, Vercel, GitHub Pages, or a custom server**.

## Installation on Mobile

Once deployed:

1. Open the web app URL on your mobile browser.
2. Tap **"Add to Home Screen"**.
3. The app installs like a native application.

You can also share the installation link using a **QR code**.

For help getting started with Flutter development, view the online documentation:  
https://docs.flutter.dev/
