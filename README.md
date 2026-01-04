# Kiss Swap Mobile

React Native (Expo) mobile application for Kiss Swap Platform - AI-powered face swap video generation.

## Features (Planned)

- **Authentication**: JWT-based login/signup
- **Template Gallery**: Browse kiss/hug/face-swap templates
- **Camera Integration**: Take selfie or upload from gallery
- **Job Creation**: Select template, create render job
- **Push Notifications**: Job completion alerts
- **Dashboard**: View job status, download results
- **Credit Management**: In-app purchases (iOS/Android)

## Tech Stack

- **Framework**: Expo (React Native)
- **Router**: Expo Router (file-based routing)
- **Styling**: NativeWind (Tailwind for React Native)
- **State Management**: React Context + SWR
- **API Client**: Axios
- **Auth**: JWT tokens (secure storage)
- **Camera**: expo-camera
- **Media**: expo-media-library

## Getting Started

```bash
# Install dependencies
pnpm install

# Start development server
pnpm start

# Run on iOS simulator
pnpm ios

# Run on Android emulator
pnpm android
```

Scan QR code with Expo Go app (iOS/Android)

## Environment Variables

Create `.env`:

```bash
EXPO_PUBLIC_API_URL=http://localhost:3001
```

## Project Structure

```
kiss-swap-mobile/
├── app/                    # Expo Router (file-based routing)
│   ├── (auth)/            # Auth screens (login, signup)
│   │   ├── login.tsx
│   │   └── signup.tsx
│   ├── (tabs)/            # Tab navigation (home, templates, profile)
│   │   ├── index.tsx
│   │   ├── templates.tsx
│   │   └── profile.tsx
│   ├── create/            # Job creation flow
│   │   ├── select-template.tsx
│   │   ├── upload-selfie.tsx
│   │   └── confirm.tsx
│   ├── jobs/[id].tsx      # Job detail screen
│   ├── _layout.tsx        # Root layout
│   └── index.tsx          # Entry screen
├── components/            # React components
│   ├── ui/               # Reusable UI components
│   ├── TemplateCard.tsx
│   ├── JobStatusBadge.tsx
│   └── VideoPlayer.tsx
├── lib/                   # Utilities
│   ├── api.ts            # API client
│   └── storage.ts        # Secure storage (JWT)
├── assets/               # Images, fonts
└── app.json              # Expo config
```

## API Integration

Communicates with backend API at `EXPO_PUBLIC_API_URL`:

- `POST /auth/signup` - Create account
- `POST /auth/login` - Get JWT token
- `GET /templates` - List templates
- `POST /jobs` - Create render job
- `GET /jobs/:id` - Get job status

## Development Roadmap

### Phase 1: MVP (Month 1-2)
- [ ] Expo Router setup
- [ ] Authentication screens
- [ ] Template gallery with infinite scroll
- [ ] Camera integration (expo-camera)
- [ ] Job creation flow
- [ ] Dashboard with job list
- [ ] Video player (expo-av)

### Phase 2: Enhancement (Month 3-4)
- [ ] Push notifications (expo-notifications)
- [ ] In-app purchases (expo-iap)
- [ ] Social sharing
- [ ] Offline mode
- [ ] App Store submission (iOS)
- [ ] Play Store submission (Android)

### Phase 3: Advanced (Month 5-6)
- [ ] AR face preview
- [ ] Template marketplace
- [ ] User-generated templates
- [ ] Referral system

## Build & Deploy

### EAS Build (Expo Application Services)

```bash
# Install EAS CLI
npm install -g eas-cli

# Login to Expo
eas login

# Configure build
eas build:configure

# Build for iOS
eas build --platform ios

# Build for Android
eas build --platform android

# Submit to App Store
eas submit --platform ios

# Submit to Play Store
eas submit --platform android
```

## Backend Repository

Backend API: [kiss-swap-backend](https://github.com/polymotto/kiss-swap-backend)

## License

Private - Polymotto © 2026
