# MileageMate

MileageMate is a production-ready Expo Router app for tracking vehicle fuel refills completely offline. It stores entries in local SQLite, calculates mileage and cost-per-distance metrics, visualizes trends with charts, and persists preferences with Zustand + AsyncStorage.

## Stack

- Expo SDK 54
- React Native + Expo Router
- TypeScript
- `expo-sqlite`
- React Hook Form
- Zod
- Zustand
- React Native Chart Kit
- React Native Reanimated
- AsyncStorage

## Features

- Dashboard with average mileage, monthly expense, total distance, cost per kilometer, and latest refill summary
- Add and edit fuel entries with Zod validation
- Odometer sequence protection against invalid readings
- Auto-calculated total amount from liters and price per liter
- Paginated fuel history with search, pull-to-refresh, and swipe edit/delete actions
- Reports for mileage trend, monthly expense, and cost-per-distance
- Settings for currency, distance units, theme mode, and JSON export
- Offline-first local SQLite storage

## Project Structure

```text
src/
|-- app/                    # Expo Router routes
|   |-- (tabs)/             # Dashboard, History, Reports, Settings
|   `-- entry/              # Add/Edit entry flows
|-- components/             # Reusable UI, charts, forms, layout primitives
|-- constants/              # App-wide constants
|-- database/               # SQLite setup, migrations, seed data, repository layer
|-- hooks/                  # Bootstrap + theming hooks
|-- services/               # Business workflows and export logic
|-- store/                  # Zustand stores
|-- theme/                  # Navigation + design tokens
|-- types/                  # Shared TypeScript models
`-- utils/                  # Dates, formatters, calculations, validation
```

`src/app` is the Expo Router root and is enabled via `.env`:

```env
EXPO_ROUTER_APP_ROOT=src/app
```

## Setup

1. Install dependencies:

```bash
pnpm install
```

2. Start the app:

```bash
pnpm start
```

3. Open it in Expo Go, an Android emulator, or a development build.

## Useful Scripts

```bash
pnpm start
pnpm android
pnpm ios
pnpm web
pnpm lint
pnpm typecheck
```

## Data Model

SQLite table: `fuel_entries`

- `id`
- `date`
- `odometer`
- `liters`
- `price_per_liter`
- `total_amount`
- `full_tank`
- `notes`
- `created_at`

The app stores odometer values internally in kilometers. If the user selects miles in Settings, input and display values are converted at the edges so reports remain consistent.

## Business Logic

Core utility functions live in `src/utils/metrics.ts`:

- `calculateMileage()`
- `calculateCostPerKm()`
- `monthlySummary()`
- `averageMileage()`

## Export

Settings includes a JSON export action that:

- reads the local SQLite entries
- includes current app settings
- writes a temporary JSON file
- opens the native share sheet when available

## EAS Android Build

`eas.json` is already included with `development`, `preview`, and `production` profiles.

Preview APK:

```bash
pnpm exec eas build -p android --profile preview
```

Production AAB:

```bash
pnpm exec eas build -p android --profile production
```

## Verification Completed

These checks were run successfully in this workspace:

```bash
pnpm typecheck
pnpm lint
pnpm exec expo export --platform android --output-dir dist
```

The Android export completed successfully, which verifies the current router setup and Metro bundle for Android.
# MilageMate
