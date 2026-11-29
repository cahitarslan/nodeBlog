**English** | [Türkçe](README.tr.md)

<p align="center">
  <img src="docs/assets/banner.png" alt="Node blog: a blog with Express, MongoDB and Handlebars views: posts, categories, search." width="100%">
</p>

<p align="center">
  <img alt="Learning archive" src="https://img.shields.io/badge/status-learning%20archive-2f5bd3?labelColor=1f2937">
  <img alt="Node.js Express" src="https://img.shields.io/badge/Node.js-Express-2f5bd3?labelColor=1f2937&logo=nodedotjs&logoColor=white">
  <img alt="2022" src="https://img.shields.io/badge/year-2022-2f5bd3?labelColor=1f2937">
</p>

# Node blog

> **Learning archive.** I wrote this while learning, in 2022. It is kept as a record and is read-only: not maintained and not meant for production use.

A blog written with Node.js in July and August 2022, to learn Express and MongoDB. Posts with cover images, categories, search, user sign-up and sign-in with sessions, an admin area and a contact form that sends e-mail.

## What's inside

| Path | What it holds |
|---|---|
| `app.js` | Express app, sessions stored in MongoDB, Handlebars setup |
| `models` | Mongoose models: `Post`, `Category`, `User` |
| `routes` | Site, posts, users, contact and `admin` routes |
| `views` | Handlebars layouts, partials, site and admin pages |
| `helpers` | Handlebars helpers |
| `public` | Static files |

Main packages: Express 4, Mongoose 5, express-handlebars, express-session with connect-mongo, express-fileupload, Nodemailer.

## Running it

Needs Node.js and a local MongoDB. `npm install`, then `npm start` (runs `app.js` with nodemon).

## Where my work is now

This repository is a snapshot of how I learned, not how I build today. For current work see [payment-core](https://github.com/cahitarslan/payment-core), [aldanma](https://github.com/cahitarslan/aldanma), [evrakci](https://github.com/cahitarslan/evrakci) and [cahitarslan.com](https://cahitarslan.com).
