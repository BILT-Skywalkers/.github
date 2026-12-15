# Pod

A small grocery order should be easy. You are out of oat milk, or you want eggs and coffee before the week runs out, and one or two items would cover it. A short restock should work the same way. Delivery pricing treats that like a full shop. Oat milk, bananas, a dozen eggs, and coffee come to $22.46, and the small-order fee plus delivery bring that bag to $30.45. Under the store minimum, a restock gets the same treatment. You end up waiting until the list is long enough to justify the fee.

Your neighbors are often in the same spot, ordering from the same store. When the building uses Bilt, Pod reads the building and the unit from the lease. You order the one or two things you actually need, or the restock you were putting off, and add them to a cart the building has open. You can also open a cart and leave it up for a couple of hours so someone else can add a short list of their own. Once the cart passes a minimum cost, the cart is locked and one delivery covers it. You pay for your own groceries. Pod places one order for the building, which is what makes a one-item run or a short restock worth doing. People sharing the cart can see the total. They can't see your name, your unit, or what you bought, and you can't see theirs. Whop holds your card until the cart goes ahead. If it never fills, the hold is released.

The live site is [pod-building-carts.netlify.app](https://pod-building-carts.netlify.app). Payments run in Whop's sandbox, so no real money moves. Built for the Bilt hackathon in December 2026.

## Demo

[Watch the demo](https://youtu.be/MZRUS4TgXDw)

## How it fits together

![Diagram of Pod. Netlify serves the app and the API. AWS stores the data and closes each cart. Bilt handles sign-in, Whop holds the card, Claude plans a shopping list, and a String browser reads brand sites.](pod-architecture.png)

Yellow means test mode or a simulated step. A dashed line is built and turned off on the live site.

## Sponsor tracks

![Sponsor tracks for Bilt, Whop, Netlify, String, Vert, and Peri.](sponsor-tracks.jpg)

## Repos

[pod-backend](https://github.com/BILT-Skywalkers/pod-backend) is the version that ships. It holds the React app, the API, payments, and the workflow that closes a cart.

[pod-frontend](https://github.com/BILT-Skywalkers/pod-frontend) is a copy of the web app. Make changes in `apps/web` inside pod-backend.

[pod-ios](https://github.com/BILT-Skywalkers/pod-ios) is the iPhone app. It uses the same API.
