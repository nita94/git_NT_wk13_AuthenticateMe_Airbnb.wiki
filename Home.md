# Welcome to My Project Wiki

## Table of Contents

- [API Documentation](#api-documentation)
  - [User Authentication/Authorization](#user-authenticationauthorization)
  - [Spots](#spots)
  - [Reviews](#reviews)
  - [Bookings](#bookings)
- [Database Schema Design](#database-schema-design)
- [Features](#features)

## API Documentation

### User Authentication/Authorization

- All endpoints that require authentication
- All endpoints that require proper authorization
- Get the Current User
- Log In a User
- Sign Up a User

### Spots

- Get all Spots
- Get all Spots owned by the Current User
- Get details of a Spot from an id
- Create a Spot
- Add an Image to a Spot based on the Spot's id
- Edit a Spot
- Delete a Spot

### Reviews

- Get all Reviews of the Current User
- Get all Reviews by a Spot's id
- Create a Review for a Spot based on the Spot's id
- Add an Image to a Review based on the Review's id
- Edit a Review
- Delete a Review

### Bookings

- Get all of the Current User's Bookings
- Get all Bookings for a Spot based on the Spot's id
- Create a Booking from a Spot based on the Spot's id
- Edit a Booking
- Delete a Booking

## Database Schema Design

- [View Database Schema Design](./images/airbnb_dbdiagram.png)

## Features

- Landing Page - List of all spots
- View Spot Details
- View Rating & Reviews
- Create a New Spot
- Post a Review
- Manage Spots
  - Update a Spot
  - Delete a Spot
  - Delete a Review
- Store Shape