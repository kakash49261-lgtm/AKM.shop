# AKM Shop – Anything Kart Marketplace 🛒📱

**AKM Shop (Anything Kart Marketplace)** is a production-ready, enterprise-grade Android e-commerce application developed in Kotlin. It features an XML-first architecture with Jetpack Compose interoperability, MVVM design pattern, Hilt dependency injection, Firebase backend integration, Room local database, Retrofit REST API client, and DataStore preferences.

---

## 📑 Assignment Requirement Checklist (Phases 1–13)

| Phase | Description | Completion Status |
| :---: | :--- | :---: |
| **Phase 1** | Technology Stack & Initial Auth XML Layouts | ✅ **Completed** |
| **Phase 2** | Firebase Backend Infrastructure (Auth, Firestore, Storage, Rules) | ✅ **Completed** |
| **Phase 3** | Authentication System (Signup, Login, Password Reset, Session Persistence) | ✅ **Completed** |
| **Phase 4** | Home Screen & Product Listing Grid with DiffUtil & Glide | ✅ **Completed** |
| **Phase 5** | Product Details Screen, Multi-Image Gallery & Rupee (`₹`) Formatting | ✅ **Completed** |
| **Phase 6** | Product Upload System (Min 3 Photos, Storage Stream & Firestore Publication) | ✅ **Completed** |
| **Phase 7** | Room Database v2 Favorites with User Account Isolation | ✅ **Completed** |
| **Phase 8** | Profile Management, Avatar Upload & Own Product Management | ✅ **Completed** |
| **Phase 9** | Retrofit FakeStore API Integration & Source-Aware Product Navigation | ✅ **Completed** |
| **Phase 10** | Settings, DataStore Preferences (Light/Dark Theme) & Password Change | ✅ **Completed** |
| **Phase 11** | Final UI Polish, Material 3 Styling & Snackbar Feedback | ✅ **Completed** |
| **Phase 12** | Final Integration, Seller Controls (Delete Listing) & Bug Fixing | ✅ **Completed** |
| **Phase 13** | Submission Preparation, README Documentation & Debug APK Verification | ✅ **Completed** |

---

## 🌟 Implemented Features & Modules

### 🔐 1. Authentication & Session Security
- **Firebase Authentication**: Email and password registration, login, and password reset.
- **Transactional User Creation**: Saves user profiles (`uid`, `fullName`, `email`, `createdAt`) to Cloud Firestore (`users/{userId}`) with automatic account rollback if profile write fails.
- **Session Protection**: Real-time `authStateFlow` observation prevents unauthorized access and pops auth screens off the backstack upon sign-in.

### 🛍️ 2. Home Marketplace & Dual Product Feed
- **Firebase Marketplace Products**: Real-time Firestore stream (`products` collection) ordered by creation date descending with search and category filters (*All, Electronics, Fashion, Home, Books, Beauty, Sports, Other*).
- **Recommended Global Catalog**: Integrates [FakeStore REST API](https://fakestoreapi.com/) via Retrofit 2 & Gson.
- **Source-Aware ID & Price Handling**: Prefixing (`fakestore:{id}` vs `firebase:{id}`) prevents ID collisions. Formats USD (`$99.99 USD`) for FakeStore items and INR (`₹99,999.00`) for Firebase marketplace items.

### 🖼️ 3. Product Details & Multiple Image Gallery
- **Product Details View**: Renders title, price, category, complete description, and seller contact information.
- **Image Gallery**: Interactive horizontal thumbnail strip (`rvThumbnails`) updating the main image view seamlessly upon selection.
- **Room Favorites Integration**: Toggling the star FAB updates local Room database v2 state reactively.

### 📤 4. Product Upload System
- **Activity Result Photo Picker**: Selects 3–10 product photos with previews and removal controls using `GetMultipleContents()`.
- **Firebase Storage Stream**: Uploads images to `products/{userId}/{productId}/{imageId}` with byte-level progress reporting.

### 💖 5. User-Isolated Favorites (Room Database v2)
- **Local SQLite Storage**: Room Database v2 (`favorite_products` table) with composite primary key `["productId", "userId"]`.
- **User Account Isolation**: Switching accounts isolates saved items per user account.
- **Navigation**: Empty state layout features an *Explore Products* button that navigates directly to the Home screen.

### 👤 6. Profile & Account Management
- **User Profile Screen**: Displays profile photo, full name, email, member since date, and user's uploaded product list (`rvMyProducts`).
- **Seller Product Controls**: Tapping uploaded items opens options to view details or delete the listing from Cloud Firestore.
- **Avatar Upload**: Activity Result API (`GetContent()`) uploading profile photos to Firebase Storage (`users/{userId}/profile/`).

### ⚙️ 7. Settings & App Preferences
- **DataStore Preferences**: Saves Theme Mode (*Follow System Default, Light Mode, Dark Mode*) and Notification preferences locally via Jetpack DataStore Preferences.
- **Dynamic Theme Application**: Restores theme preferences on app launch in `MainActivity`.
- **Account Security**: Re-authenticates user and updates password via Firebase Auth.

---

## 🏗️ Architecture & Technology Stack

```
com.akm.shop/
├── data/
│   ├── local/          # Room DB (FavoriteProductEntity, FavoriteProductDao, AKMShopDatabase)
│   ├── model/          # Data Models (User, Product, ApiProduct, UploadProgressState)
│   ├── remote/         # Remote Data Sources (UserRemoteDataSource, ProductRemoteDataSource, StorageRemoteDataSource, FakeStoreApiService)
│   └── repository/     # Repositories (Auth, User, Product, Favorite, Storage, Recommended, Settings)
├── di/                 # Hilt Injection Modules (FirebaseModule, DatabaseModule, NetworkModule, DataStoreModule, RepositoryModule)
├── ui/
│   ├── adapter/        # ListAdapters (ProductAdapter, ApiProductAdapter, CategoryAdapter, ThumbnailAdapter, SelectedImageAdapter)
│   ├── auth/           # Fragments (Login, Register, Home, ProductDetails, UploadProduct, Favorites, Profile, Settings)
│   └── branding/       # Jetpack Compose AKMBrandingHeader component
├── utils/              # Resource sealed class & AuthValidator
└── viewmodel/          # StateFlow ViewModels (Auth, User, Home, ProductDetails, UploadProduct, Favorites, Settings)
```

---

## 🛠️ Project Setup & Firebase Instructions

### 1. **Clone & Open Project**
Open the project in Android Studio (Jellyfish / Ladybug or newer recommended).

### 2. **Firebase Console Configuration**
1. Create a project in [Firebase Console](https://console.firebase.google.com/).
2. Register an Android app with package name `com.akm.shop`.
3. Download `google-services.json` and replace the placeholder file at `app/google-services.json`.
4. Enable **Email/Password** under *Authentication > Sign-in method*.
5. Create a **Cloud Firestore Database** and deploy rules from [`firestore.rules`](file:///C:/Users/Hi/AndroidStudioProjects/AKMShop/firestore.rules).
6. Enable **Firebase Storage** and deploy rules from [`storage.rules`](file:///C:/Users/Hi/AndroidStudioProjects/AKMShop/storage.rules).

---

## 🔨 How to Build & Generate Debug APK

Execute the following command in Android Studio terminal or system command prompt:

```bash
./gradlew assembleDebug
```

### 📍 Generated APK Location
```
app/build/outputs/apk/debug/app-debug.apk
```

---

## ⚠️ Known Limitations & Testing Notes

1. **Firebase Credentials**: A placeholder `app/google-services.json` is included to enable offline Gradle compilation. A real `google-services.json` from the Firebase Console is required for cloud database operations.
2. **Push Notifications**: Notification preferences are persisted in DataStore. Cloud push delivery requires configuring Firebase Cloud Messaging (FCM) server payloads.
#   A K M . s h o p 
 
 
