# Project Context Reference - Mobile App

**Critical reminders for every AI session on the Mobile app**

This document provides essential context about the Chimera mobile app. Read this at the start of each session.

---

## 🏗️ Multi-Repository Structure

**⚠️ CRITICAL**: This is NOT a standard monorepo. You're working in a **3-repository organizational folder**.

### Repository Layout

```
Chimera/                    # Organizational folder (NOT a git repo)
├── platform/              # Git repo 1: Backend (TypeScript + Python)
├── web/                  # Git repo 2: Next.js 15 frontend
└── mobile/               # Git repo 3: Expo React Native ← YOU ARE HERE
```

**When working here (mobile):**
- Git operations only affect `mobile/` folder
- Changes don't propagate to `platform/` or `web/`
- Independent git history
- API communication via HTTP (same API as web)

**Current repository:** `mobile/` (Expo React Native)

---

## 💰 Core Business Constraint

### Template-Only Approach

**⚠️ FUNDAMENTAL RULE**: Users capture **selfies** with camera, NOT videos.

**Mobile Implications:**
- Use Expo Camera for selfie capture
- Allow camera roll for existing photos
- Reject video files during upload
- NO video recording functionality

**Implementation:**
```typescript
// ✅ Allowed
import * as ImagePicker from 'expo-image-picker'

const result = await ImagePicker.launchCameraAsync({
  mediaTypes: ImagePicker.MediaTypeOptions.Images, // Images only
  allowsEditing: true,
  quality: 0.8
})

// ❌ NEVER allow
mediaTypes: ImagePicker.MediaTypeOptions.Videos // BLOCKED
```

### Mobile-Specific Cost Considerations

**Optimize for mobile data:**
- Compress images before upload (max 2MB)
- Show upload progress
- Allow WiFi-only uploads (optional)
- Cache templates locally

```typescript
// Image compression
import * as ImageManipulator from 'expo-image-manipulator'

const compressedImage = await ImageManipulator.manipulateAsync(
  imageUri,
  [{ resize: { width: 1200 } }],
  { compress: 0.8, format: ImageManipulator.SaveFormat.JPEG }
)
```

---

## 🎚️ Tier System (Mobile Display)

### Free Tier Mobile UX
- **Badge**: Gray/Silver badge in profile
- **Camera**: Standard resolution (no HD preview)
- **Watermark Preview**: Show before job creation
- **Credits**: Prominent display "2 renders today"
- **Upgrade**: In-app purchase flow

### Starter/Pro Tier Mobile UX
- **Badge**: Premium badge with icon
- **Camera**: HD preview mode
- **Features**: No watermark, priority processing
- **Credits**: "15 renders this month"
- **Subscription**: Manage in Settings

**In-App Purchase Integration:**
```typescript
import * as InAppPurchases from 'expo-in-app-purchases'

const PRODUCTS = {
  starter_monthly: 'com.chimera.starter.monthly',
  pro_monthly: 'com.chimera.pro.monthly'
}

// Purchase flow
const { responseCode, results } = await InAppPurchases.purchaseItemAsync(
  PRODUCTS.starter_monthly
)

if (responseCode === InAppPurchases.IAPResponseCode.OK) {
  // Verify with backend
  await verifyPurchase(results)
}
```

---

## 📱 Expo & React Native Context

### Project Structure

```
mobile/
├── app/                    # Expo Router (file-based routing)
│   ├── (tabs)/            # Bottom tab navigator
│   │   ├── index.tsx      # Templates gallery
│   │   ├── create.tsx     # Create render
│   │   └── profile.tsx    # User profile
│   ├── (auth)/            # Auth stack
│   │   ├── login.tsx
│   │   └── signup.tsx
│   ├── job/
│   │   └── [id].tsx       # Job status screen
│   ├── _layout.tsx        # Root layout
│   └── +not-found.tsx
├── components/
│   ├── Camera.tsx          # Selfie camera
│   ├── TemplateCard.tsx
│   ├── JobStatusCard.tsx
│   └── CreditBadge.tsx
├── lib/
│   ├── api.ts             # API client
│   ├── auth.ts            # Auth with SecureStore
│   └── camera.ts          # Camera utilities
└── assets/
    ├── images/
    └── fonts/
```

### Expo Modules & Permissions

**Required Permissions:**
```json
// app.json
{
  "expo": {
    "permissions": [
      "CAMERA",
      "CAMERA_ROLL",
      "NOTIFICATIONS"
    ],
    "plugins": [
      "expo-camera",
      "expo-image-picker",
      "expo-notifications",
      "expo-secure-store"
    ]
  }
}
```

**Request Permissions:**
```typescript
import { Camera } from 'expo-camera'
import * as Notifications from 'expo-notifications'

// Camera permission
const { status } = await Camera.requestCameraPermissionsAsync()
if (status !== 'granted') {
  Alert.alert('Camera permission required')
  return
}

// Notification permission
const { status: notifStatus } = await Notifications.requestPermissionsAsync()
```

---

## 📷 Camera Integration

### Selfie Capture Flow

1. **Request Permission**
2. **Show Camera Preview** with guidelines (face oval)
3. **Capture Photo** with quality settings
4. **Review & Confirm** before upload
5. **Compress** for mobile data
6. **Upload** with progress indicator

```typescript
import { Camera, CameraType } from 'expo-camera'

function SelfieCamera({ onCapture }) {
  const cameraRef = useRef<Camera>(null)

  const takePicture = async () => {
    const photo = await cameraRef.current?.takePictureAsync({
      quality: 0.8,
      base64: false,
      exif: false
    })

    if (photo) {
      // Compress before sending
      const compressed = await compressImage(photo.uri)
      onCapture(compressed)
    }
  }

  return (
    <Camera
      ref={cameraRef}
      type={CameraType.front} // Selfie = front camera
      style={StyleSheet.absoluteFill}
    >
      <FaceGuideline /> {/* Oval overlay for face positioning */}
      <CaptureButton onPress={takePicture} />
    </Camera>
  )
}
```

### Image Picker (Camera Roll)

```typescript
import * as ImagePicker from 'expo-image-picker'

async function pickFromGallery() {
  const result = await ImagePicker.launchImageLibraryAsync({
    mediaTypes: ImagePicker.MediaTypeOptions.Images,
    allowsEditing: true,
    aspect: [1, 1], // Square for better face detection
    quality: 0.8
  })

  if (!result.canceled) {
    return result.assets[0].uri
  }
}
```

---

## 🔔 Push Notifications

### Job Completion Notifications

**When to notify:**
- Job status: `processing` → `completed`
- Job status: `processing` → `failed`

**Notification Setup:**
```typescript
import * as Notifications from 'expo-notifications'

// Configure handler
Notifications.setNotificationHandler({
  handleNotification: async () => ({
    shouldShowAlert: true,
    shouldPlaySound: true,
    shouldSetBadge: true
  })
})

// Schedule notification (triggered by backend push)
async function handleJobComplete(jobId: string, outputUrl: string) {
  await Notifications.scheduleNotificationAsync({
    content: {
      title: "Your video is ready! 🎉",
      body: "Tap to view your kiss/hug video",
      data: { jobId, outputUrl },
      sound: true
    },
    trigger: null // Immediate
  })
}
```

**Deep Linking:**
```typescript
// app/_layout.tsx
import * as Linking from 'expo-linking'

const linking = {
  prefixes: ['chimera://'],
  config: {
    screens: {
      job: 'job/:id' // chimera://job/123
    }
  }
}

// Handle notification tap
Notifications.addNotificationResponseReceivedListener(response => {
  const { jobId } = response.notification.request.content.data
  router.push(`/job/${jobId}`)
})
```

---

## 🔐 Authentication & Storage

### Secure Token Storage

**Use SecureStore for JWT:**
```typescript
import * as SecureStore from 'expo-secure-store'

// Save JWT
await SecureStore.setItemAsync('jwt', token)

// Get JWT
const jwt = await SecureStore.getItemAsync('jwt')

// Delete JWT (logout)
await SecureStore.deleteItemAsync('jwt')
```

**DON'T use AsyncStorage for tokens** (not encrypted)

### Auth State Management

```typescript
import { create } from 'zustand'

const useAuthStore = create((set) => ({
  user: null,
  isAuthenticated: false,
  login: async (email, password) => {
    const { user, jwt } = await api.login(email, password)
    await SecureStore.setItemAsync('jwt', jwt)
    set({ user, isAuthenticated: true })
  },
  logout: async () => {
    await SecureStore.deleteItemAsync('jwt')
    set({ user: null, isAuthenticated: false })
  }
}))
```

---

## 🔌 API Integration (Same as Web)

**Base URL:**
- **Development**: `http://localhost:3001` (use IP for physical device)
- **Production**: `https://api.chimera.example.com`

**For Physical Device Testing:**
```typescript
const API_URL = __DEV__
  ? 'http://192.168.1.100:3001' // Replace with your machine's IP
  : 'https://api.chimera.example.com'
```

**API Client:**
```typescript
// lib/api.ts
import * as SecureStore from 'expo-secure-store'

export async function createJob(imageUri: string, templateId: string) {
  const jwt = await SecureStore.getItemAsync('jwt')

  const formData = new FormData()
  formData.append('selfie', {
    uri: imageUri,
    type: 'image/jpeg',
    name: 'selfie.jpg'
  } as any)
  formData.append('template_id', templateId)

  const response = await fetch(`${API_URL}/jobs`, {
    method: 'POST',
    headers: {
      'Authorization': `Bearer ${jwt}`
    },
    body: formData
  })

  if (!response.ok) throw new Error(await response.text())
  return response.json()
}
```

---

## ⚠️ Common Gotchas (Mobile)

### 1. Camera Permissions

**Always check permissions before using camera:**
```typescript
const { status } = await Camera.getCameraPermissionsAsync()

if (status !== 'granted') {
  // Request permission
  const { status: newStatus } = await Camera.requestCameraPermissionsAsync()

  if (newStatus !== 'granted') {
    Alert.alert(
      'Permission Required',
      'Please enable camera access in Settings',
      [{ text: 'Open Settings', onPress: () => Linking.openSettings() }]
    )
    return
  }
}
```

### 2. Physical Device Testing

**Metro bundler needs your machine's IP:**
```bash
# Start Expo with LAN connection
npx expo start --lan

# Note your IP address (e.g., 192.168.1.100)
# Update API_URL in lib/api.ts
```

**Common issue**: `Network request failed`
- **Solution**: Use IP address, not `localhost`
- **Check**: Firewall allows port 3001

### 3. Image Upload Size

**Compress before upload to avoid timeout:**
```typescript
// ❌ Bad - uploads 5MB image over mobile data
const formData = new FormData()
formData.append('selfie', { uri: photo.uri, ... })

// ✅ Good - compresses to ~500KB
const compressed = await ImageManipulator.manipulateAsync(
  photo.uri,
  [{ resize: { width: 1200 } }],
  { compress: 0.7, format: ImageManipulator.SaveFormat.JPEG }
)

const formData = new FormData()
formData.append('selfie', { uri: compressed.uri, ... })
```

### 4. Offline Handling

**Show proper offline state:**
```typescript
import NetInfo from '@react-native-community/netinfo'

const [isOnline, setIsOnline] = useState(true)

useEffect(() => {
  const unsubscribe = NetInfo.addEventListener(state => {
    setIsOnline(state.isConnected ?? false)
  })
  return unsubscribe
}, [])

// Show offline banner
{!isOnline && <OfflineBanner />}

// Disable upload when offline
<Button disabled={!isOnline || uploading} />
```

---

## 📊 Key Metrics to Track (Mobile)

### User Experience Metrics
- **App Launch Time**: < 2s
- **Camera Open Time**: < 1s
- **Photo Capture Responsiveness**: Instant
- **Upload Success Rate**: > 90% (accounting for network)

### Business Metrics
- **Daily Active Users (DAU)**: Track app opens
- **Photo Capture Rate**: Camera vs Gallery
- **Push Notification Open Rate**: % who tap notifications
- **In-App Purchase Conversion**: Free → Paid

### Technical Metrics
- **Crash Rate**: < 1%
- **Network Error Rate**: < 10% (mobile networks vary)
- **Battery Impact**: Monitor background activity

---

## 🔗 Related Documentation

- **WORKFLOW.md** - Daily development workflow (same as platform/web)
- **AI-ROLES.md** - AI team roles and Notion integration (same as platform/web)
- **TEAM-GUIDE.md** - Unified quick reference for mobile
- **CLAUDE.md** (root) - General Claude Code guidance
- **platform/docs/** - Backend API reference
- **web/docs/** - Web frontend reference

---

## 📱 Project-Specific Context

**For Mobile (this repo):**
- Focus: Expo React Native app (iOS + Android)
- Primary language: TypeScript + React Native
- Critical: Camera integration, push notifications, offline mode, in-app purchases
- API: Same backend as web (HTTP REST)
- Special: Physical device testing, permissions, native modules

**For Web:**
- Next.js 15 frontend
- See `web/docs/CONTEXT.md`

**For Platform:**
- Backend API + GPU worker
- See `platform/docs/CONTEXT.md`

---

**Last Updated:** 2026-01-04
**Remember**: Image-only, compress uploads, handle offline, request permissions
