# Captain Shark

Captain Shark is a personal finance web app built with React. It is an early-stage project: the routing, navigation bar and landing page are in place, and the Login/Register and Captain Shark pages are placeholders for now.

> Built as a hackathon project for Capital One's Black Hispanic Tech Summit, in the Full Stack & Leveraging AI track. Placed 3rd out of 10 teams

## Built with

- React 19 (Create React App)
- React Router 7
- React Icons
- Oswald font from Google Fonts

## Pages

| Route | Page |
| --- | --- |
| `/` | Landing page |
| `/login-register` | Login / Register (placeholder) |
| `/captainshark` | Captain Shark (placeholder) |

## Run it locally

You need Node.js and npm.

```bash
git clone https://github.com/Slicorish/CaptainSharkMainPg.git
cd CaptainSharkMainPg
npm install
npm start
```

Then open http://localhost:3000 in your browser.

## Project structure

```
src/
  App.js            routes
  index.css         global styles
  assets/           images
  components/
    navbar/         top navigation and mobile menu
    hero/           landing page
    login-register/ login and sign-up page
    captainshark/   main app page
```
