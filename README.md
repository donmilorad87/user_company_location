# User & Company Location

A small TypeScript app that generates a random user and a random company with Faker and shows both on a Google Map with clickable markers and info windows. It is a practice project for TypeScript classes, interfaces and the Google Maps JavaScript API, bundled with Parcel.

## Features

- **Fake data** - `User` and `Company` share a `Utils` base class that uses `@faker-js/faker` to create a name (person or company), a random latitude/longitude and, for companies, a catchphrase.
- **`Mappable` interface** - anything with a name, a location and an `infoWindowContent()` method can be placed on the map.
- **Google Maps** - loaded with `@googlemaps/js-api-loader`; markers use `AdvancedMarkerElement`, and clicking a marker opens an `InfoWindow` with the user or company details.
- **Click to add markers** - clicking anywhere on the map drops a new marker.
- **Location picker dialog** - the "Chose Location" button opens a `<dialog>` with a second map.
- **IndexedDB** - on start the app opens (or creates) a `store` database with an `app` object store and writes an initial record.

## Tech stack

- TypeScript
- Google Maps JavaScript API (`@googlemaps/js-api-loader`, `@types/google.maps`)
- `@faker-js/faker`
- Parcel (bundler and dev server)
- `dotenv` for the API key
- Docker (optional, `node:21-alpine` image)

## Getting started

You need a Google Maps API key with the Maps JavaScript API enabled.

```bash
cp example.env .env        # then set GOOGLE_API_KEY
npm install
npx parcel index.html      # dev server, default http://localhost:1234
```

`npm run build` starts Parcel with `src/index.ts` as the entry instead.

### Docker

A `Dockerfile` is included that installs the dependencies and Parcel globally, so you can build the image and work inside it:

```bash
docker build -t user_company_location .
```

## Project structure

```
.
├── index.html             # page layout, map containers and dialog
├── example.env            # GOOGLE_API_KEY template
├── Dockerfile
└── src/
    ├── index.ts           # entry point
    └── Components/
        ├── App.ts         # IndexedDB setup, wires user, company and maps
        ├── Map.ts         # Google Maps wrapper and Mappable interface
        ├── Utils.ts       # shared Faker-based base class
        ├── User.ts
        └── Company.ts
```

## License

See [LICENSE](LICENSE).
