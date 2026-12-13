# ZAT Website

**Live demo:** https://zat-website.vercel.app · **API:** [ZAT-website-api](https://github.com/Alrasheed-Adil/ZAT-website-api)

A scholarship platform. Students browse partner universities (China, Rwanda and master's programmes), submit a scholarship application and contact support. Staff review everything in an admin panel.

## Features

- University listings and scholarship pages
- Student application form and support form
- Admin panel behind a login: review applications and support requests, update their status, and export them to Excel (`xlsx`)

## Tech stack

React, React Router, Bootstrap, Axios, Animate.css, SheetJS (`xlsx`). The back end is a separate Express and MongoDB API.

## Run locally

```bash
npm install
npm start
```

The app calls the deployed API at `https://zat-website-api.onrender.com`.
