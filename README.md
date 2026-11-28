# Halfshaft Garage

A one-page landing site for a car repair workshop, with a 3D car on a lift built in [three.js](https://threejs.org/).

## What's on the page

- **3D service bay:** the car rises on a two-post lift when the page loads. Drag to walk around it, and click the markers to see inspection points.
- **Services:** six cards that tilt as the mouse moves over them and flip to show what each job includes.
- **How a job runs:** a five-step timeline that fills in as you scroll.
- **Fault-code lookup:** type an OBD-II code (for example P0420) to get a plain-English explanation.
- **Booking form:** builds a printable-style job card as you type. It does not send anything anywhere.

## Run it

It's a single static file. Open `index.html` in a browser, or serve the folder:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000.

three.js (r128) and the Google Fonts load from CDNs, so an internet connection is needed.

## Placeholder content

The business name, address, phone number, prices and review figures are made up. Replace them before using the site for a real workshop.
