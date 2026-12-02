Student Management

REST API


Lab Assignment 2 

– Web Dev III (Node.js & Express). A REST API for student records that stores data in an in-memory array instead of a database. It comes with a minimal web frontend.


npm install
npm start


Open http://localhost:3000 to use the frontend. The API is served at http://localhost:3000/students.



**Project structure**


app.js                        Express server setup, middleware and route mounting
routes/studentRoutes.js       Modular routing (express.Router) + middleware chaining
controllers/studentController.js  Business logic for CRUD (MVC controller)
middleware/logger.js          Custom logger (method, URL, status, time, duration)
middleware/validateStudent.js Validates :id and the request body
middleware/errorHandler.js    404 handler + central error handler
data/students.js              In-memory student array (the model/data layer)
public/                       Minimal frontend (HTML, CSS, JS)
