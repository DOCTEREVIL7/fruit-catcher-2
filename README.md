# Fruit Catcher

A beginner-level two-player browser game project created during my early JavaScript learning.

## About the project

Fruit Catcher is a simple multiplayer game prototype. Two players join with their names, control baskets, and collect falling fruit while their scores are tracked.

## Features in the current code

- Player name entry
- Two-player game setup
- Shared game state and player information using Firebase Realtime Database
- Falling fruit with multiple fruit images
- Player movement using the **Left** and **Right Arrow** keys
- Separate scores for the two players

## Built with

- JavaScript
- HTML
- CSS
- p5.js and p5.play
- Firebase Realtime Database

## Running the project

This project uses Firebase Realtime Database. To run your own copy:

1. Set up a Firebase project and enable Realtime Database.
2. Add your own Firebase web-app configuration in `index.html`.
3. Make sure the database rules are configured appropriately for your test environment.
4. Open the project through a local web server.

The original repository contains an older Firebase configuration, so review and replace it with your own before deploying a separate copy.

## Learning context

This is an older beginner project from my early programming practice through guided online lessons. The work involved a mixture of provided lesson code and my own coding or modifications. It is best understood as a learning project, not a finished or independently developed commercial game.

## Possible improvements

- Add proper game-end and winner handling
- Improve player and score validation
- Add clearer instructions and responsive layout
- Review Firebase database security rules before any public deployment
