# Steady Alpha 0.3

Open index.html in a modern browser to use Steady. Alpha 0.3 keeps the Alpha 0.1 and 0.2 data model and adds training analysis, review comparisons, category labels, dashboard card controls, filtered workout history, integrity checks, and workout CSV export.

Use Data → Download backup to export all app data as JSON. Export workouts CSV exports workout sets for spreadsheets. Import replaces current app data after confirmation; Steady first retains a previous-save recovery copy. Keep a downloaded JSON backup before clearing browser data or changing devices. Data stays in this browser and does not sync.

## Analytics rules

- Workout volume is the sum of logged weight × reps across sets, normalized to kg-reps. Bodyweight sets without logged weight are excluded from weighted volume.
- Muscle frequency counts distinct training days for each primary muscle group over the past 30 days. It does not estimate actual muscle stimulus.
- Individual exercise records use the highest logged load; Epley estimates are shown only when a weighted 2–10 rep set exists. The Big Three tested and estimated maxes remain distinct.
- Reviews compare the selected rolling 7-day or 30-day period with the immediately previous period. Habit consistency still uses calendar days and does not adjust for each habit frequency label.
- Suggestions use logged data and simple rules. Repeated obstacles mean repeated wording, not an inferred cause. Milestone dates are recorded from Alpha 0.3 onward.

## Platform limits

The Focus timer cannot block other apps. iPhone installation requires hosting these files over HTTPS and using Safari Add to Home Screen. The project has not been deployed or visually tested on a physical iPhone.
