WanderTravel

A full-stack vacation rental listing app inspired by Airbnb. Users can browse stays, create their own listings with photos, and leave reviews.

Features
Sign up, log in and log out (Passport.js local authentication)
Create, view, edit and delete listings
Edit and delete controls restricted to the listing owner
Image uploads stored on Cloudinary
Star ratings and comments on listings
Server-side validation of listings and reviews with Joi
Persistent sessions stored in MongoDB
Flash messages and custom error page
Toggle to show the 18% GST label next to prices


Tech Stack
Layer	Technology
Backend	Node.js, Express 5
Database	MongoDB Atlas, Mongoose
Views	EJS, ejs-mate, Bootstrap 5, Font Awesome
Authentication	Passport, passport-local-mongoose, express-session, connect-mongo
Uploads	Multer, Cloudinary
Validation	Joi
