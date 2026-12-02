# JustFriends

A peer-to-peer marketplace Android app for the Korean market: list what you
want to sell, browse by category, chat with the buyer or seller, and arrange
shipping or a local handover.

> **Status:** older work, not maintained. Published for the code.

## Features

- Accounts — sign up, log in, public profiles, edit profile
- Listings — post an item with photos, browse categories and subcategories
- Search with filters and sorting
- Favourites and "my listings" / selling views
- In-app chat — chat list and one-to-one threads
- Reviews — leave one, read all for a seller
- Shipping details and a donate-to-a-foundation option at checkout
- Location picking through the **Kakao Maps** API, which is what Korean users expect rather than Google Maps
- Push notifications via Firebase Cloud Messaging

## Built with

Kotlin · MVVM with ViewModels and repositories · ViewBinding · Navigation
Component · Firebase (Auth, FCM) · Retrofit · Kakao Maps API · Glide

## Running it

Needs your own `app/google-services.json`, a Kakao REST API key, and the
backend this app talks to. Published as source rather than as a runnable demo.

## Licence

MIT — see [LICENSE](LICENSE).
