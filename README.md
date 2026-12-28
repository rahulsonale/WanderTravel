# WanderTravel – Vacation Rental Listing Platform

A full-stack vacation rental listing application inspired by Airbnb, built using Node.js, Express.js, MongoDB, and EJS. Users can explore vacation stays, create and manage their own property listings, upload images, and share reviews and ratings.

## Features

- User registration, login and logout using Passport.js local authentication.
- Create, view, edit and delete vacation rental listings.
- Listing ownership authorization to restrict edit and delete operations.
- Upload and manage listing images using Cloudinary.
- Add reviews and star ratings to listings.
- Server-side validation of listings and reviews using Joi.
- Persistent user sessions stored in MongoDB.
- Flash messages for success and error notifications.
- Custom error handling and error pages.
- Toggle to display the 18% GST label alongside listing prices.

## Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express 5 |
| Database | MongoDB Atlas, Mongoose |
| Views | EJS, ejs-mate |
| Styling | Bootstrap 5, Font Awesome |
| Authentication | Passport.js, passport-local-mongoose |
| Session Management | express-session, connect-mongo |
| Image Uploads | Multer, Cloudinary |
| Validation | Joi |



### Environment Variables

Create a `.env` file in the project root:

```env
ATLASDB_URL=your_mongodb_connection_string
SESSION_SECRET=your_session_secret
CLOUD_NAME=your_cloudinary_cloud_name
CLOUD_API_KEY=your_cloudinary_api_key
CLOUD_API_SECRET=your_cloudinary_api_secret
```





## Authentication & Security

- Passport.js local strategy for user authentication.
- MongoDB-backed session persistence.
- Listing ownership verification before editing or deleting listings.
- Joi validation for incoming listing and review data.
- Centralized error handling.
- Environment variables for sensitive configuration.

## Planned Improvements

- Implement functional search and category filters.
- Add server-side authorization for review deletion.
- Redirect users to their originally requested page after login.
- Improve listing discovery and filtering experience.
