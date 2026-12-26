# CountryAPI_js

A small jQuery page from January 2017 that pulls country data from the REST Countries API. Pick a country from the drop-down and it shows the name, flag, capital, population, region and currencies, with a link to more details on geognos.com.

## Status

Hobby project from 2017, not maintained, and **no longer works as written**: the API it calls (`https://restcountries.eu/rest/v1/all`) has been shut down. REST Countries now lives at restcountries.com with a different response format, so `js/main.js` would need updating to use it. A copy was hosted at prayashm97.github.io/country.

## How it works

- On load, `js/main.js` requests the full country list and fills the `<select>` with each country's name and two-letter code.
- When you choose a country, it requests the list again, finds the matching entry and writes the details into the table.
- Flags come from `geognos.com/api/en/countries/flag/<code>.png`, and the "For More Details" link points to the country's geognos.com page.

## Stack

- Plain HTML and CSS (`index.html`, `stylesheet.css`, Google Fonts "Neuton")
- jQuery 1.12.4 from Google's CDN

## Run

Open `index.html` in a browser, or serve the folder with any static file server. There is nothing to install or build.

## Tests

None.
