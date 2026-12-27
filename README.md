# Car Rental Web App

Responsive Single-Page Application (SPA) for a car rental company, built with HTML, CSS, JavaScript, JSON, localStorage and the Fetch API.

**Live demo:** [antonioosss.github.io/HawryloCarsRent](https://antonioosss.github.io/HawryloCarsRent/)

## Screenshots

| Home page | Car offers |
| --- | --- |
| ![Home page](screenshots/home.png) | ![Car offers](screenshots/cars.png) |

| Reservation form | Mobile view |
| --- | --- |
| ![Reservation form](screenshots/reservation-form.png) | ![Mobile view](screenshots/mobile.png) |


## Features

- Responsive design (desktop and mobile)
- Dynamic content loaded from a JSON file with the Fetch API
- Reservation form with validation
- Reservation management: create, edit, delete
- Data stored in the browser's localStorage

## Tech stack

HTML5, CSS3, JavaScript (vanilla), JSON, localStorage, Fetch API

## How to run

Just open the **[live demo](https://antonioosss.github.io/HawryloCarsRent/)**, or run it locally:

The app loads data with `fetch()`, so it has to be served over HTTP. Opening `index.html` directly from disk (`file://`) will not work in most browsers.

1. Clone the repository:
   ```bash
   git clone https://github.com/Antonioosss/HawryloCarsRent.git
   cd HawryloCarsRent
   ```
2. Start a simple local server, for example:
   ```bash
   python -m http.server 8000
   ```
   or use the **Live Server** extension in VS Code.
3. Open `http://localhost:8000` in your browser.

## Project structure

```
├── css/          # styles
├── data/         # JSON data (cars)
├── images/       # images
├── js/           # application logic
└── index.html    # entry point
```

## Author

Antoni Hawryło – [GitHub](https://github.com/Antonioosss)
