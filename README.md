# Snowfall

Snowfall is a winter sports storefront built for the Web Design and Programming course. The catalog includes 33 products across winter apparel, accessories, sleds, and ski gear.

## Submission

[Open Snowfall_Submission.zip](./Snowfall_Submission.zip) and select **Download raw file**. The archive includes the four-page project report, the frontend and backend source code, and a PostgreSQL backup.

## Features

- Product categories and curated gear sets
- Product details, size selection, and stock tracked by size
- A shopping cart, demo checkout, and customer order history
- Firebase sign-in with separate customer and administrator roles
- Product Q&A and admin tools for adding products, updating stock, and answering questions

## Run locally

Extract the ZIP and open **SourceCode/README.md** for the full setup instructions. It covers restoring `database/snowfall.dump`, configuring Firebase, and starting the app.

The frontend uses React and Material UI. The backend uses Java, Spring Boot, and PostgreSQL. Start Spring Boot with `./gradlew bootRun` from `SourceCode/backend`. In another terminal, run `npm install` followed by `npm run dev` from `SourceCode/frontend`.

The storefront opens at [localhost:5173](http://localhost:5173/). Checkout creates a demo order, and no payment is collected.
