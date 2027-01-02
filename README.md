# Steady Alpha 0.4.2

Steady is a local-first personal habit, fitness, strength, goals, reflection, and focus tracker. This Alpha 0.4.2 release continues the existing feature set and data model, updating the version labels and PWA cache identity.

Open `index.html` in a modern browser for local use. The hosted app is served over HTTPS at [brendie259.github.io/steady-app](https://brendie259.github.io/steady-app/). The existing local-storage key remains `steady_app_v1`; data stays in that browser and does not sync to other devices.

Use **Data → Download backup** to export all app data as JSON. **Export workouts CSV** exports workout sets for spreadsheets. Import replaces current app data after confirmation; Steady first retains a previous-save recovery copy. Keep a downloaded JSON backup before clearing browser data or changing devices.

## Included features

- Dashboard, editable habits and historical check-offs, goals with milestones, daily check-ins, statistics, and data-based progress reviews.
- Exercise library, custom exercises, workout templates and logs, workout history, strength records, and Big Three tested and estimated max tracking.
- JSON backup and restore, workout CSV export, and customizable preferences.
- Installable-web-app metadata, Apple touch icon, and a versioned offline service worker.

## Analytics rules

- Workout volume is the sum of logged weight × reps across sets, normalized to kg-reps. Bodyweight sets without logged weight are excluded from weighted volume.
- Muscle frequency counts distinct training days for each primary muscle group over the past 30 days. It does not estimate actual muscle stimulus.
- Individual exercise records use the highest logged load; Epley estimates are shown only when a weighted 2–10 rep set exists. The Big Three tested and estimated maxes remain distinct.
- Reviews compare the selected rolling 7-day or 30-day period with the immediately previous period. Habit consistency uses calendar days and does not adjust for each habit frequency label.
- Suggestions use logged data and simple rules. Repeated obstacles mean repeated wording, not an inferred cause. Milestone completion dates are stored when a milestone is marked done.

## iPhone testing

The hosted site uses HTTPS, a standalone manifest display mode, and an Apple touch icon. To install, open the site in Safari on iPhone, tap **Share → Add to Home Screen**, leave **Open as Web App** enabled when offered, and tap **Add**. Launch Steady from its Home Screen icon, test navigation, create and save a test habit, close the app, reopen it, and confirm the habit remains. Physical iPhone installation and persistence have not yet been tested.

The Focus timer cannot block other apps. PWA behavior can vary across iOS versions and should be confirmed on a physical iPhone before calling the release fully validated.
