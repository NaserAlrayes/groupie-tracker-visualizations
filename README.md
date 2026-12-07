# groupie-tracker-visualizations

![Go](https://img.shields.io/badge/Go-1.21-00ADD8?logo=go&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-1572B6?logo=css3&logoColor=white)
![Reboot01](https://img.shields.io/badge/Reboot01-Go%20track-111111)

The redesigned version of [groupie-tracker](https://github.com/NaserAlrayes/groupie-tracker). Same Go server and data from the [Groupie Trackers API](https://groupietrackers.herokuapp.com/api), with a new design focused on showing the data clearly and making the site easy to use.

## Run it

```bash
go run .
```

Then open http://localhost:8080

## What changed from groupie-tracker

- A full new stylesheet in plain CSS (no frameworks): layout, colours, cards and spacing
- A clearer artist page, with the members, album info and concerts easier to read
- Matching styled error pages
- Works on phones as well as desktops

## Features

- **Home page** with every artist and their picture
- **Artist page** with members, creation date, first album and concert locations and dates
- Readable locations (for example `north_carolina-usa` becomes `North Carolina, USA`)
- Data fetched once from the API and kept in memory
- Error pages for 400, 404, 405 and 500
- Standard library only: `net/http`, `encoding/json` and `html/template`

## Routes

| Route | Method | What it shows |
|---|---|---|
| `/` | GET | All artists |
| `/artist/{id}` | GET | One artist's details |
| `/static/` | GET | CSS |

## Project structure

```
groupie-tracker-visualizations/
├── main.go         starts the server
├── api.go          gets the data from the API and keeps it in memory
├── handlers.go     pages and error handling
├── templates/      HTML pages
└── static/         CSS
```

## Author

**Naser Alrayes**, built at [Reboot01](https://reboot01.com) in Bahrain, part of the 01 Edu curriculum.
