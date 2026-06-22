# Fooddly Deployment Guide

## Prerequisites

- Node.js 18+
- pnpm 9+
- Flutter 3.27+
- Turso account
- Upstash Redis account
- Firebase project (for FCM)
- Google Maps API key

## Environment Setup

1. Copy `.env.example` to `.env` and fill in your credentials:
```bash
cp .env.example .env
```

2. **Turso Database:**
```bash
turso db create fooddly
turso db show fooddly --url
turso db tokens create fooddly
```

3. **Upstash Redis:**
   - Create a Redis database at https://console.upstash.com
   - Copy the REST URL and token

4. **Better Auth:**
```bash
openssl rand -hex 32
```
Set as `BETTER_AUTH_SECRET`

5. **Google Maps:**
   - Get API key from https://console.cloud.google.com
   - Enable Maps SDK for Android/iOS/Web

6. **Firebase:**
   - Create project at https://console.firebase.google.com
   - Enable Cloud Messaging
   - Download `google-services.json` for Android
   - Download `GoogleService-Info.plist` for iOS

## Local Development

### 1. Install dependencies
```bash
pnpm install
```

### 2. Database migrations
```bash
pnpm db:generate
pnpm db:migrate
```

### 3. Start the API
```bash
cd apps/api
npm install
npm run dev
```

### 4. Start the admin dashboard
```bash
cd apps/admin
npm install
npm run dev
```

### 5. Run Flutter apps
```bash
# Customer app
cd apps/customer
flutter pub get
flutter run

# Driver app
cd apps/driver
flutter pub get
flutter run
```

## Production Deployment

### Option 1: Docker Compose
```bash
docker-compose -f docker/docker-compose.yml up -d
```

### Option 2: Vercel + Turso + Upstash

**API (Hono):**
```bash
cd apps/api
npm install
npm run build
# Deploy to Vercel as a Node.js serverless function
vercel --prod
```

**Admin Dashboard (Next.js):**
```bash
cd apps/admin
npm install
npm run build
vercel --prod
```

**Flutter Apps:**
```bash
cd apps/customer
flutter build apk --release
flutter build ios --release

cd apps/driver
flutter build apk --release
flutter build ios --release
```

## CI/CD

The project includes GitHub Actions workflows:
- Lint & Type Check
- API build verification
- Admin dashboard build
- Flutter analyze for both apps

Push to `main` branch to trigger CI.

## Architecture Overview

```
fooddly/
├── apps/
│   ├── api/          # Hono API server (port 3001)
│   ├── admin/        # Next.js admin dashboard (port 3000)
│   ├── customer/     # Flutter customer app
│   └── driver/       # Flutter driver app
├── packages/
│   ├── db/           # Drizzle ORM schema + Turso client
│   └── shared/       # Zod schemas + TypeScript types
├── docker/           # Docker configuration
├── .github/          # CI/CD workflows
└── .env.example      # Environment variables template
```

## API Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | /api/auth/register | Register new user |
| POST | /api/auth/login | Login |
| POST | /api/auth/logout | Logout |
| GET | /api/auth/session | Get current session |
| GET | /api/restaurants | List restaurants |
| GET | /api/restaurants/:id | Get restaurant details |
| POST | /api/restaurants | Create restaurant |
| PUT | /api/restaurants/:id | Update restaurant |
| DELETE | /api/restaurants/:id | Delete restaurant |
| GET | /api/products | List products |
| GET | /api/products/:id | Get product details |
| POST | /api/orders | Create order |
| GET | /api/orders | List orders |
| GET | /api/orders/:id | Get order details |
| PATCH | /api/orders/:id/status | Update order status |
| POST | /api/orders/:id/assign-driver | Assign driver |
| GET | /api/drivers/profile | Get driver profile |
| PATCH | /api/drivers/location | Update GPS location |
| PATCH | /api/drivers/availability | Toggle online/offline |
| GET | /api/drivers/orders | Get assigned orders |
| POST | /api/drivers/:orderId/accept | Accept delivery |
| GET | /api/admin/stats | Dashboard stats |
| GET | /api/admin/users | List all users |
| PATCH | /api/admin/users/:id | Update user |
| GET | /api/admin/drivers | List drivers |
| PATCH | /api/admin/drivers/:id | Update driver status |
| GET | /api/admin/restaurants | List all restaurants |
| PATCH | /api/admin/restaurants/:id | Update restaurant status |

## WebSocket Events

Connect to `ws://localhost:3001/ws?userId={id}&role={role}`

- `subscribe_order` - Subscribe to order updates
- `driver_location` - Broadcast driver GPS position
- `order_status` - Order status change notification
- `new_order` - New order alert for drivers / restaurant
