# MVP Tracker — Project Overview

**Status:** Initial project brief  
**Last updated:** 2026-12-30

## 1. Product concept

MVP Tracker is a mobile outdoor journal and mapping tool for recording activities, places, routes, and observations in nature.

The initial personal use cases are:
- Mushroom foraging
- Fishing (winter and summer)
- Hiking and outdoor trips
- General nature observations

The longer-term ambition is to evolve the personal tool into a product that can serve other users.

## 2. Product direction

- **Platforms:** Android and iOS.
- **Initial audience:** The project owner as the first real-world user.
- **Long-term direction:** A reusable product for a wider audience.
- **Development approach:** Build incrementally, learn through implementation, and validate features in real outdoor conditions.
- **Target discussed:** A first field-testable version around summer 2027. This is an aspiration, not a committed release date.

## 3. Core idea

The app should do more than record where a user went. It should preserve useful context about each place and visit:
- Where it happened
- When it happened and for how long
- Weather conditions, including relevant historical weather
- What the user observed
- Photos, videos, audio, and notes
- How the user reached the place
- How the user can return to a parked vehicle or another access point

## 4. Key product principles

1. **Offline-first:** Core recording must work without an internet connection; data can sync when connectivity returns.
2. **Battery-conscious:** GPS and background activity must be configurable and efficient.
3. **Independent records:** A point or observation can exist without being attached to a trip.
4. **Extensible activity types:** The design should allow new outdoor activities without redesigning the whole product.
5. **Preserve original data:** Original audio and user-entered content should remain available even when AI-generated transcription or analysis is added.
6. **Practical before clever:** Prioritize reliable field use over unnecessary complexity.

## 5. Main concepts (initial, not final database schema)

- **Activity / Trip:** An outing such as a fishing trip, hike, or mushroom-foraging session.
- **Place / Feature:** A geographic object such as a point, line, or polygon, with descriptive attributes.
- **Observation:** Something noticed or recorded at a place or during an activity.
- **Track:** A time-ordered series of GPS positions recorded during movement.
- **Access point:** A place where the user enters or leaves an area.
- **Vehicle point:** The saved parking location used for return navigation.

These concepts need refinement during requirements and architecture work.
