# Pod

Neighbors in a Bilt building shop on their own, then join one building cart. A small order can clear the delivery minimum. Each person pays only their share, and Pod places one order for the building.

The live site is [pod-building-carts.netlify.app](https://pod-building-carts.netlify.app). Payments run in Whop's sandbox, so no real money moves. Built for the Bilt hackathon in December 2026.

## Demo

[Watch the demo](pod-demo.mp4) (4 minutes, recorded on localhost).

## How it fits together

![Diagram of Pod. Netlify serves the app and the API. AWS stores the data and closes each cart. Bilt handles sign-in, Whop holds the card, Claude plans a shopping list, and a String browser reads brand sites.](pod-architecture.png)

Yellow means test mode or a simulated step. A dashed line is built and turned off on the live site.

## Repos

[pod-backend](https://github.com/BILT-Skywalkers/pod-backend) is the version that ships. It holds the React app, the API, payments, and the workflow that closes a cart.

[pod-frontend](https://github.com/BILT-Skywalkers/pod-frontend) is a copy of the web app. Make changes in `apps/web` inside pod-backend.

[pod-ios](https://github.com/BILT-Skywalkers/pod-ios) is the iPhone app. It uses the same API.
