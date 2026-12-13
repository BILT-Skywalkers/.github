# Pod

If you order groceries for yourself, the fees are the expensive part. Oat milk, bananas, a dozen eggs, and coffee come to $22.46. The small-order fee and delivery bring that bag to $30.45. A neighbor in the same building can be placing the same kind of order, for the same store, and paying those fees again, because you each checked out alone.

You already live in that building. When the building uses Bilt, Pod reads the building and the unit from the lease. You pick your own groceries, then add them to a cart the building has open, or you open one and leave it up for a couple of hours. Once the cart passes $35, one delivery covers it. You pay for your own groceries and $2 toward that delivery. Pod places a single order. People sharing the cart can see the total. They can't see your name, your unit, or what you bought, and you can't see theirs. Whop holds your card until the cart goes ahead. If it never fills, the hold is released.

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
