# MatchPointOld

MatchPointOld is the earlier Expo/React Native prototype for MatchPoint. It explored the initial sports meetup concept with tabs for home, matches, social activity, messages, and profile screens before the project moved to the newer Flutter implementation in MatchPoint.

## Features

- Expo Router mobile app shell.
- Tab navigation for home, matches, social, messages, and profile.
- Early sports matching and social app screens.
- Web compatibility shims for Expo/React Native web builds.

## Tech Stack

- Expo
- React Native
- TypeScript
- Expo Router
- React Navigation
- Lucide React Native

## Project Structure

- app/(tabs) - main tab screens
- app/_layout.tsx - app-level layout
- hooks/useFrameworkReady.ts - framework readiness hook
- web - web compatibility shims
- package.json - scripts and dependencies

## Relationship to MatchPoint

This repo is historical. The current main version is MatchPoint, which is a Flutter/Supabase rewrite with maps, auth, player discovery, court selection, and richer mobile app structure.

## Getting Started

Install dependencies and start Expo:

```bash
npm install
npm run dev
```

## Status

Historical prototype. Keep this repo available for project evolution context, but point portfolio visitors to the main MatchPoint repo.
