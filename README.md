# YelpCamp

YelpCamp is a campground sharing app built with Node.js, Express, MongoDB, and EJS. Visitors can browse campgrounds, search by campground name or author, and view campground details and user profiles. Registered users can add campgrounds, leave comments, and like listings.

## Preview

Campground listings with sample data:

![YelpCamp campground listings with sample data](screenshot.png)

## Features

- Paginated campground listings and search
- Campground pages with descriptions, prices, images, coordinates, and a Mapbox map
- Registration and login with Passport
- Campground and comment creation, editing, and deletion; owners and administrators can edit or delete content
- User profiles and password reset by email

## Getting started

### Prerequisites

- Node.js and npm
- A running MongoDB server, local or hosted

This project uses older dependencies and does not specify supported Node.js or MongoDB versions.

### Install and run

```sh
git clone https://github.com/lbento27/YelpCamp.git
cd YelpCamp
npm install
npm start
```

By default, the app connects to `mongodb://localhost:27017/yelp_camp` and listens on port `3000`. Start MongoDB before using the app, then open [http://localhost:3000](http://localhost:3000).

To override the defaults or configure optional integrations, create a `.env` file in the project root. For example:

```dotenv
DATABASEURL=mongodb://localhost:27017/yelp_camp
PORT=3000
MAPBOXCODE=your_public_mapbox_access_token
ADMINCODE=your_admin_registration_code
GMAILPW=your_gmail_credential
```

All variables are optional for basic local use. `.env` is ignored by Git; do not commit credentials.

| Variable | Purpose |
| --- | --- |
| `DATABASEURL` | MongoDB connection string; defaults to the local `yelp_camp` database. |
| `PORT` | HTTP port; defaults to `3000`. |
| `MAPBOXCODE` | Mapbox access token used by campground detail pages. The token is sent to browsers, so use a public token rather than a secret token. |
| `ADMINCODE` | Code that can be entered during registration to create an administrator. Keep it private. |
| `GMAILPW` | Credential used for password-reset email. The Gmail sender address is hard-coded in `routes/user.js`, so a working setup requires access to that account or a code change; email delivery is not configured by default. |

## Using the app

1. Browse or search campgrounds from the home page.
2. Sign up or log in to add a campground, comment, or like a listing.
3. Add a campground with an image URL, description, price, and optional latitude and longitude. When coordinates are omitted, the model uses its default coordinates.
4. Open a campground to see its details and comments. Owners can edit or delete their own campgrounds and comments; administrators can also manage them.

The database starts empty. `seeds.js` is not run by default and its current active code removes campgrounds rather than adding sample data; do not enable it if you want to keep existing listings.

## Project structure

- `app.js` — application setup, database connection, and route mounting
- `routes/` — campground, comment, authentication, and user routes
- `models/` — Mongoose models for campgrounds, comments, and users
- `middleware/` — login and ownership checks
- `views/` and `public/` — EJS templates and stylesheets

## Deployment notes

This is a legacy app and should be reviewed before public deployment. The session secret is hard-coded, the default session store is in memory, and password-reset links are constructed with HTTP. The reset email code also depends on a hard-coded Gmail sender and may require changes to work with current Gmail authentication.
