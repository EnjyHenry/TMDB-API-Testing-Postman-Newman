# 🎬 TMDB API Testing – Postman & Newman

API testing project for [The Movie Database (TMDB) API](https://developer.themoviedb.org/docs). The goal was to verify that the API behaves correctly and reliably across the main user scenarios, by validating not only status codes but also response structure, required fields, and data accuracy.

## 📊 Results at a glance

| Metric | Value |
|---|---|
| Requests | 12 |
| Assertions | 53 |
| Automated test scripts | 24 |
| Real issue found | 1 (`Now Playing` date range) |

## 🧪 Scenarios covered

- Authentication setup and verification (Bearer token)
- Search movies by keyword
- Search TV shows by name
- Movie details & credits
- Person (actor/director) details
- Discover movies by genre & get the genre list
- Popular movies & Now Playing movies
- TV show details
- Add a movie to the watchlist (**POST**)

## ✅ What each test validates

- **Status codes** (e.g. 200 for success, 401 for invalid auth)
- **Response structure** (expected keys and data types)
- **Required fields** (present and not empty)
- **Data accuracy** (values match the request, e.g. date ranges, genre IDs, pagination)

## CI with Jenkins

The collection also runs in Jenkins, so the tests run automatically instead of by hand.

Pipeline stages:
1. Checkout the repository from GitHub
2. Verify Newman is installed
3. Run the Postman collection with Newman, using the environment file stored as a Jenkins credential
4. Publish the HTML report as a build artifact

The run is wrapped in `catchError(buildResult: 'UNSTABLE')`, so a failing assertion marks the build unstable instead of failing it, and the report still publishes on every build. No token is stored in the repository, because the environment file lives in a Jenkins credential.

![Newman run dashboard](screenshots/newman-dashboard.jpg)

## 🐞 Finding: `Now Playing` date range inconsistency

The `Now Playing` endpoint returned data outside the range it declares in its own response.

- **Expected:** every `release_date` falls between `dates.minimum` 2026-10-28 and `dates.maximum` 2026-12-09, the range the response declares for itself
- **Actual:** one result came back with `release_date` 2026-07-29, about three months before `dates.minimum`
- **Test that caught it:** Confirm results are within the valid date range (Scenario 9, API-TC-043)

> Status code was 200, so the issue would have been missed without validating the data itself.

## 🛠️ Tools

- **Postman** – building requests, authentication, environment variables, test scripts
- **Newman** – running the collection from the command line and generating HTML reports
- **TMDB public API** – system under test
- **Jenkins** – running the collection automatically and publishing the HTML report

## 📁 Project structure

```
├── screenshots/
│   └── newman-dashboard.jpg
├── reports/
│   └── report.html
├── Jenkinsfile
├── TMDB.postman_collection.json
└── README.md
```

## ▶️ How to run

1. Install [Node.js](https://nodejs.org/), then install Newman and the HTML reporter:

   ```bash
   npm install -g newman newman-reporter-htmlextra
   ```

2. Get a TMDB API token from your TMDB account settings.
3. Create an environment file with your token (do **not** commit your real token):

   ```
   token = <your TMDB Bearer token>
   ```

4. Run the collection:

   ```bash
   newman run TMDB.postman_collection.json \
     -e TMDB.postman_environment.json \
     -r cli,htmlextra \
     --reporter-htmlextra-export reports/report.html
   ```

5. Open `reports/report.html` in your browser.

## 📚 What I learned

- Designing and organizing a structured Postman collection from scratch
- Setting up Bearer-token authentication and managing environment variables
- Working with both GET and POST requests
- Writing assertions that validate data, not just status codes
- Handling dynamic data such as date ranges and pagination
- Running a full collection with Newman and reading automated reports
- Thinking about API testing end to end: from searching for data to performing real actions on it
