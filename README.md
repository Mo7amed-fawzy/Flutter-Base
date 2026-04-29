# Flutter Base

[![Flutter](https://img.shields.io/badge/Flutter-02569B?style=for-the-badge&logo=flutter&logoColor=white)](https://flutter.dev/)
[![Dart](https://img.shields.io/badge/Dart-0175C2?style=for-the-badge&logo=dart&logoColor=white)](https://dart.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A production-ready Flutter boilerplate built with Clean Architecture, designed for scalability, maintainability, and real-world applications.

This project provides a solid foundation with modern tools, best practices, and pre-configured integrations, allowing developers to focus on building features rather than setup.

## ✨ Features

- **Clean Architecture**: Organized into Domain, Data, and Presentation layers for better separation of concerns.
- **Routing**: Implemented with `go_router` for declarative navigation.
- **State Management**: Powered by `flutter_bloc` for predictable state handling.
- **Backend Integration**: Seamless connection to Supabase for backend services.
- **Local Storage**: Utilizes Hive CE for efficient local data persistence.
- **Secure Storage**: Support for secure data storage.
- **Localization**: Multi-language support with `easy_localization`.
- **Networking**: HTTP client using `dio` for API interactions.
- **Responsive UI**: Adaptive layouts with `flutter_screenutil`.
- **Material 3 Theming**: Modern design system integration.
- **Native Splash Screen**: Customizable app launch screen.
- **Environment Configuration**: Managed via `.env` files.
- **Code Generation**: Ready for build_runner and related tools.

## 📁 Project Structure

```
lib/
├── src/
│   ├── core/           # Shared utilities, constants, services
│   ├── data/           # Data sources, models, repository implementations
│   ├── domain/         # Entities, repositories (interfaces), use cases
│   ├── presentation/   # UI, blocs, pages, widgets
│   └── config/         # Routing, theme, app setup
```

## 🛠️ Tech Stack

| Layer       | Tools                          |
|-------------|--------------------------------|
| State       | flutter_bloc                   |
| Routing     | go_router                      |
| Backend     | Supabase                       |
| Networking  | dio                            |
| Storage     | Hive CE, SharedPreferences, Secure Storage |
| Localization| easy_localization              |
| Utilities   | logger, fpdart                 |

## 🚀 Getting Started

### Prerequisites

- Flutter SDK (version 3.0 or higher)
- Dart SDK
- A Supabase account for backend services

### Installation

1. **Clone the repository**
   ```bash
   git clone <your-repo-url>
   cd flutter-base
   ```

2. **Install dependencies**
   ```bash
   flutter pub get
   ```

3. **Run code generation**
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```

4. **Setup environment variables**

   Create a `.env` file in the root directory:

   ```
   SUPABASE_URL=https://your-project.supabase.co
   SUPABASE_ANON_KEY=your-anon-key
   API_URL=https://api.example.com
   ```

5. **Configure Supabase**

   Update the initialization in `lib/main.dart`:

   ```dart
   await Supabase.initialize(
     url: dotenv.env['SUPABASE_URL']!,
     anonKey: dotenv.env['SUPABASE_ANON_KEY']!,
   );
   ```

6. **Run the application**
   ```bash
   flutter run
   ```

## 🌍 Localization

To generate localization keys after editing translation files:

```bash
flutter pub run easy_localization:generate \
  -S assets/translations \
  -O lib/src/core/i18n \
  -o locale_keys.g.dart
```

## 💾 Hive (Local Database)

1. Annotate your models with `@HiveType`.
2. Add fields with `@HiveField`.
3. Regenerate adapters:
   ```bash
   dart run build_runner build --delete-conflicting-outputs
   ```

## 🎨 Splash Screen Setup

1. Add your splash image to `assets/images/splash.png`.
2. Update `flutter_native_splash` configuration in `pubspec.yaml`:
   ```yaml
   flutter_native_splash:
     color: "#4790f0"
     image: assets/images/splash.png
   ```
3. Generate the splash screen:
   ```bash
   dart run flutter_native_splash:create
   ```

## 🔐 Permissions Setup

### Android

Edit `android/app/src/main/AndroidManifest.xml` and add necessary permissions:

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.CAMERA"/>
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION"/>
```

### iOS

Edit `ios/Runner/Info.plist` and add required permission descriptions.

Update `ios/Podfile` with permission macros for `permission_handler`.

## 📦 Dependencies Overview

Key packages included:

- `flutter_bloc`: State management
- `go_router`: Routing
- `supabase_flutter`: Backend integration
- `dio`: Networking
- `hive_ce`: Local storage
- `easy_localization`: Localization
- `flutter_dotenv`: Environment variables

## 🧪 Development Tips

- Use a feature-based structure within the Presentation layer.
- Keep business logic within the Domain layer.
- Avoid placing logic directly in UI components.
- Utilize repositories as an abstraction layer.

## 🚧 Future Improvements

- CI/CD pipeline integration (e.g., GitHub Actions)
- Comprehensive unit and widget testing setup
- Feature module generator
- Standardized error handling

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository.
2. Create a feature branch (`git checkout -b feature/AmazingFeature`).
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`).
4. Push to the branch (`git push origin feature/AmazingFeature`).
5. Open a Pull Request.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 💡 Notes

This boilerplate is designed to scale from small applications to enterprise-level projects with minimal refactoring required.