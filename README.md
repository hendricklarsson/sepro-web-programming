# SEPRO Web Programming

A training prototype that teaches beginners to build web pages with HTML, CSS and JavaScript.

**This is a demo.** It is not an official Sarawak Energy service, and its certificates are samples.

## Features

- **Lessons:** six lessons, from a profile page to a calculator and an AI-generated school website. Learners type the target code and see the page update live.
- **Mini-games:** four games between lessons that unlock the next step.
- **Individual or team:** play alone or as a team, with a certificate for each member.
- **Validator:** paste or open any HTML page to find errors and get the code explained.
- **Admin area:** unlock lessons, complete tests, set the certificate signer and preview the certificate.

## Try it

1. Enter any name and choose **Start Learning**.
2. Open **Lesson 1** and type the target code into the editor.
3. Open **Validator**, paste some HTML and choose **Validate**.
4. Open **Admin** with the password `demo` to unlock every lesson and preview a sample certificate.

## Run it

Open `index.html` in a browser. There is nothing to install or build.

## How it works

The app is one self-contained HTML file with React, fonts and icons embedded. It has no backend: names and progress are kept in each visitor's own browser, so visitors do not see each other's changes. The demo admin password is checked in the page itself, so it is not real security.
