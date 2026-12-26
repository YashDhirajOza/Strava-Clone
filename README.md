# Run tracker in one HTML file

A running app in one HTML file. Press start, put the phone in your pocket, and see your route drawn on the map with distance, time and pace.

## What it does

- Follows your position with the browser's GPS and draws the line live
- Distance in km, time, and pace in minutes per km
- Pause and continue. The break does not count
- Saves your runs on your phone, and shows an old route again when you press it

Your runs stay in the browser (`localStorage`). There is no account and no server that knows where you live.

## Use it

GPS works only on `https` or on `localhost`:

```bash
python -m http.server
```

Then open <http://localhost:8000>. On a phone, put the file on any free https host, such as GitHub Pages.

## The small maths inside

The Earth is round, so the distance between two GPS points uses the **haversine formula**. The run is the sum of many short steps.

The name is a wink. This project has no connection to Strava. The map is by [Leaflet](https://leafletjs.com) and OpenStreetMap.

---

By [Yash Oza](https://yash-oza.vercel.app), data science student in Ahmedabad. More: [projects](https://yash-oza.vercel.app/projects/) · [GitHub](https://github.com/YashDhirajOza)
