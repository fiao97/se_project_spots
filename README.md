# Spots

An interactive image-sharing site

## Description

Spots is a responsive image-sharing page where a user can showcase photos from
places they've visited. The layout is built mobile-first and adapts fluidly from
large desktop screens down to small phones.

The page is made up of four main sections:

- **Header** — the Spots logo.
- **Profile** — the user's avatar, name, and description, along with "Edit Profile"
  and "New Post" buttons.
- **Cards** — a responsive grid of photo cards, each with an image, a title, a
  like button and a delete button.
- **Footer** — a simple copyright line.

The card grid uses CSS Grid with `auto-fit` so cards reflow into as many columns as
the screen can fit, and collapses to a single column on narrow screens. The profile
section uses Flexbox and restacks vertically below the 627px breakpoint so the avatar,
name, and buttons stay readable on mobile. Images are set to preserve their aspect
ratio and fill their card without distortion.

The project is written in semantic HTML and organized with the BEM methodology — each
block lives in its own CSS file under `src/blocks/`, imported through `src/pages/index.css`.
All data (profile and cards) comes from the TripleTen Around API, so changes are saved
on the server and stay after the page is reloaded.

## Features

- **Dynamic cards** — cards are loaded from the server with the Fetch API and
  rendered with an HTML `<template>`.
- **Edit profile** — a modal form updates the user's name and description on the server.
- **Edit avatar** — hovering over the profile picture shows an "Edit Avatar" button
  that opens a form to change the avatar.
- **New post** — a modal form saves a new card to the server and adds it to the top
  of the grid.
- **Like** — clicking the heart likes or unlikes the card, and the state is saved on
  the server.
- **Delete** — the trash icon opens a confirmation modal before the card is deleted
  from the server.
- **Image preview** — clicking a card image opens a modal with a larger version
  and its caption.
- **Form validation** — every form checks its inputs as you type, shows the
  browser's error message under each field, and keeps the Save button disabled
  until the form is valid.
- **Loading states** — buttons change to "Saving..." or "Deleting..." while a
  request is in progress.
- **Modal UX** — modals close with the Escape key or by clicking the dark overlay.

## Project Pitch Videos

Check out these videos, where I describe my project and some challenges I faced
while building it:

- [Spots – Responsive layout (HTML & CSS)](https://drive.google.com/file/d/1EtQOikCPkZ_35kPEeeTCKIM_YGqKQEyl/view?usp=drive_link)
- [Spots Stage 9 – Form validation and modal UX](https://www.loom.com/share/a19814db13e74c29bacb717552c462e1)
- [Spots Final Stage – API integration](https://www.loom.com/share/61142c593cbb4a78855828f10d5b82c2)

## Tech Stack

- HTML5 (semantic markup, `<template>`)
- CSS3 (Flexbox, Grid, media queries)
- JavaScript (ES6 modules, classes, Promises, Fetch API)
- REST API (GET, POST, PATCH, PUT, DELETE requests)
- Webpack and Babel
- BEM methodology
- Responsive design
- Git & GitHub Pages

## Deployment

This webpage is deployed to GitHub Pages

- Deployment link: https://fiao97.github.io/se_project_spots/

## Running the project locally

1. Clone the repository
2. Run `npm install`
3. Run `npm run dev` to start the development server
4. Run `npm run deploy` to build and publish to GitHub Pages
