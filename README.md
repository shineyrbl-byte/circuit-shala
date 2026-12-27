# Circuit Shala

Batteries, bulbs and switches. Nobody gets a shock, except the teacher.

**Play it: https://shineyrbl-byte.github.io/circuit-shala/**

![Circuit Shala](screenshot.png)

## How to play

Draw wires, switches and resistors between the dots. Eight tasks, from one bulb to two doorbells, and a free board with all parts. Tap a switch to turn it.

## How it works

A real little circuit simulator: it solves Kirchhoff’s current law for every dot. A task counts only if it is right for every position of the switches.

Plain HTML, CSS and JavaScript. No build step and no accounts. The rules are in `logic.js` and the screen is in `app.js`.

## Run it

```
npm run dev
npm test
```

Then open http://localhost:4190.
