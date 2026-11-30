# UnipiCityVibe

An Android app for finding and booking events around the city and on campus.

Built for a mobile development course at the University of Piraeus (2026).

<p>
  <img src="docs/images/events.png" width="200" alt="Events list">
  <img src="docs/images/event-details.png" width="200" alt="Event details">
  <img src="docs/images/create-event.png" width="200" alt="Create an event">
  <img src="docs/images/bookings.png" width="200" alt="My bookings">
</p>

## What it does

- Browse upcoming events and open one for the details, price and location (opens in your maps app)
- Book a ticket and keep your bookings in one place, each with its own booking code
- Create your own events with a date, price, image and coordinates
- Get a notification when an event is close to where you are
- Have the event description read out loud, or move around the app with voice commands ("Home", "Bookings", "Settings")
- Light and dark theme, larger text, and English, Greek or Spanish

## Built with

Java, Android SDK (min SDK 24), Firebase Authentication and Realtime Database, Google Play location services, Android text-to-speech and speech recognition.

## Run it

1. Open the project in Android Studio.
2. Create a Firebase project with Email/Password auth and a Realtime Database, then put its `google-services.json` in `app/`.
3. Run it on an emulator or a phone.
