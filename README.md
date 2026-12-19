<div align="center">

# BiriApp

**A social events app: find what's happening in a city, join in, and talk to the people going.**

<img src="https://img.shields.io/badge/React%20Native-0.76-61DAFB?style=flat-square&logo=react&logoColor=black"/>
<img src="https://img.shields.io/badge/TypeScript-5-3178C6?style=flat-square&logo=typescript&logoColor=white"/>
<img src="https://img.shields.io/badge/platform-iOS%20%C2%B7%20Android-111111?style=flat-square"/>

</div>

---

## Features

- **Browse by place** – pick a country, then a city, and see its upcoming events
- **Events** – event detail pages, creating your own events, and a "My Events" tab
- **Chat** – conversation list and one-to-one chat screens
- **Profiles** – your own profile, other users' profiles and settings
- **Auth** – login and registration with floating-label form inputs
- Dark theme with a single purple accent, bottom-tab navigation and native stack transitions

## Stack

| Layer | Tech |
| --- | --- |
| App | React Native 0.76, TypeScript |
| Navigation | React Navigation 7 (native stack + bottom tabs) |
| UI | Custom theme, Material Community Icons |
| API | [biriapp-backend](https://github.com/furkanozelge/biriapp-backend): Express, MongoDB |

## Structure

```
src/
  App.tsx            navigation setup (auth stack + main tabs)
  theme.ts           colours and spacing
  screens/           Login, Register, Countries, CityEvents, EventDetail,
                     CreateEvent, MyEvents, Chat, ChatDetail, Profile,
                     UserProfile, Settings
  components/        shared UI (FloatingLabelInput)
  data/              country and city seed data
```

## Run locally

```bash
npm install
cd ios && bundle install && bundle exec pod install && cd ..   # iOS only
npm start
npm run ios      # or: npm run android
```

Requires Node 18+ and a working React Native environment ([setup guide](https://reactnative.dev/docs/set-up-your-environment)).
