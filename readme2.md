EXPRESS.JS LAB – SIMPLE OUTPUT-FOCUSED PROGRAMS
Experiments 4 to 8 | Simplified code | Windows + VS Code + Postman
Purpose: These versions reduce the number of files and repeated code while preserving the aims, routes, database actions and expected outputs from your supplied lab manuals.
Before you start
•	Install Node.js and MongoDB Community Server. Open MongoDB Compass and connect to mongodb://127.0.0.1:27017.
•	Use a separate folder for each experiment. Do not put all five app.js files in one project.
•	In VS Code, open the experiment folder, open Terminal → New Terminal, and run the commands shown.
•	To stop a running server, press Ctrl + C in its terminal.
•	For Postman requests with JSON, choose Body → raw → JSON. Use the HTTP method and URL shown in each experiment.
Important: how to run
node app.js
If the terminal says the server is running, leave that terminal open and test the URL in Postman or a browser.
Quick index
•	Experiment 4 – Hierarchical routing in Express.js
•	Experiment 5 – Request validation using express-validator
•	Experiment 6 – Create and Read students in MongoDB (POST and GET)
•	Experiment 7 – Update and Delete students in MongoDB (PUT and DELETE, with POST/GET for testing)
•	Experiment 8 – User registration and login with bcrypt password hashing

 EXPERIMENT 4 – HIERARCHICAL ROUTING
Aim: Configure nested routes in Express and display student, profile and marks pages.
1. Create the project
mkdir Exp4
cd Exp4
npm init -y
npm install express
2. Files to create
•	app.js (all route and controller logic is kept in one file for easier execution).
Code – app.js
const express = require("express");
const app = express();
 
// Middleware: prints the request method and URL
const logger = (req, res, next) => {
  console.log("Method:", req.method);
  console.log("URL:", req.url);
  next();
};
 
// Apply logger to student-related routes
app.use("/college/students", logger);
 
// Student home
app.get("/college/students", (req, res) => {
  res.send("Student Home Page");
});
 
// Student profile routes
app.get("/college/students/profile/view", (req, res) => {
  res.send("Student Profile View Page");
});
 
app.get("/college/students/profile/:id", (req, res) => {
  res.send("Student Profile ID: " + req.params.id);
});
 
// Marks routes
app.get("/college/marks/view", (req, res) => {
  res.send("Student Marks View Page");
});
 
app.get("/college/marks/:id", (req, res) => {
  res.send("Marks of Student ID: " + req.params.id);
});
 
app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
Run and check the output
node app.js
•	GET http://localhost:3000/college/students → Student Home Page
•	GET http://localhost:3000/college/students/profile/view → Student Profile View Page
•	GET http://localhost:3000/college/students/profile/123 → Student Profile ID: 123
•	GET http://localhost:3000/college/marks/view → Student Marks View Page
•	GET http://localhost:3000/college/marks/123 → Marks of Student ID: 123
Why this works: the URL contains the hierarchy /college → /students or /marks → the specific page. The :id part is a route parameter, read using req.params.id. The logger's next() allows the request to continue to the matching route.

 EXPERIMENT 5 – REQUEST VALIDATION
Aim: Validate name, email and age in an Express POST request using express-validator.
1. Create the project
mkdir Exp5
cd Exp5
npm init -y
npm install express express-validator
2. Files to create
•	app.js (validation rules, route and server are combined in one file).
Code – app.js
const express = require("express");
const { body, validationResult } = require("express-validator");
 
const app = express();
app.use(express.json());
 
app.post("/user/register", [
  body("name").notEmpty().withMessage("Name is required"),
  body("email").isEmail().withMessage("Invalid email format"),
  body("age").isInt({ min: 18 }).withMessage("Age must be at least 18")
], (req, res) => {
  const errors = validationResult(req);
 
  if (!errors.isEmpty()) {
    return res.status(400).json({ errors: errors.array() });
  }
 
  res.send("Validation Successful");
});
 
app.listen(3000, () => {
  console.log("Server running at http://localhost:3000");
});
Run and test
node app.js
Postman: POST http://localhost:3000/user/register
Valid JSON:
{
  "name": "John",
  "email": "john@gmail.com",
  "age": 25
}
Expected response: Validation Successful
Invalid JSON:
{
  "name": "",
  "email": "abc",
  "age": 15
}
Expected response: a 400 response containing these validation messages:
•	Name is required
•	Invalid email format
•	Age must be at least 18
Why this works: body() defines checks for fields in the incoming JSON. validationResult(req) collects any failed checks. If there are no errors, the success message is sent.

 EXPERIMENT 6 – MONGODB POST AND GET
Aim: Create student records in MongoDB and retrieve all student records using Express and Mongoose.
1. Create the project
mkdir Exp6
cd Exp6
npm init -y
npm install express mongoose
2. Files to create
•	app.js (schema, database connection, POST route, GET route and server).
Code – app.js
const express = require("express");
const mongoose = require("mongoose");
 
const app = express();
app.use(express.json());
 
// Connect to MongoDB
mongoose.connect("mongodb://127.0.0.1:27017/studentDB")
  .then(() => console.log("Connected to MongoDB"))
  .catch(err => console.log("MongoDB error:", err.message));
 
// Student collection structure
const Student = mongoose.model("Student", new mongoose.Schema({
  name: { type: String, required: true },
  usn: { type: String, required: true, unique: true },
  branch: { type: String, required: true },
  semester: { type: Number, required: true }
}));
 
// POST: insert a student
app.post("/students", async (req, res) => {
  try {
    const student = await Student.create(req.body);
    res.status(201).json({
      message: "Student created successfully",
      student
    });
  } catch (err) {
    res.status(500).json({ message: "Error creating student", error: err.message });
  }
});
 
// GET: display all students
app.get("/students", async (req, res) => {
  try {
    const students = await Student.find();
    res.status(200).json({
      message: "Students retrieved successfully",
      students
    });
  } catch (err) {
    res.status(500).json({ message: "Error retrieving students", error: err.message });
  }
});
 
app.listen(3000, () => console.log("Server running at http://localhost:3000"));
Run and test
node app.js
Wait for “Connected to MongoDB” in the terminal.
1) Postman – POST http://localhost:3000/students
{
  "name": "Rahul S",
  "usn": "4VV23CS007",
  "branch": "CSE",
  "semester": 5
}
Expected message: Student created successfully. The returned JSON also contains the saved student.
2) Postman – GET http://localhost:3000/students
Expected message: Students retrieved successfully, followed by the students array.
Check MongoDB Compass → studentDB → students to see the saved record.
Why this works: the schema defines allowed student fields; Student.create(req.body) saves the submitted JSON; Student.find() retrieves all documents. express.json() makes the JSON available through req.body.

 EXPERIMENT 7 – MONGODB UPDATE AND DELETE
Aim: Update and delete student records in MongoDB using the student's USN.
1. Create the project
mkdir Exp7
cd Exp7
npm init -y
npm install express mongoose
2. Files to create
•	app.js (schema, database connection, routes and server).
Code – app.js
const express = require("express");
const mongoose = require("mongoose");
 
const app = express();
app.use(express.json());
 
mongoose.connect("mongodb://127.0.0.1:27017/studentDB")
  .then(() => console.log("Connected to MongoDB"))
  .catch(err => console.log("MongoDB error:", err.message));
 
const Student = mongoose.model("Student", new mongoose.Schema({
  name: { type: String, required: true },
  usn: { type: String, required: true, unique: true },
  branch: { type: String, required: true },
  semester: { type: Number, required: true }
}));
 
// Create a record first, so you have something to update/delete
app.post("/students", async (req, res) => {
  try {
    const student = await Student.create(req.body);
    res.status(201).json({ message: "Student created successfully", student });
  } catch (err) {
    res.status(500).json({ message: "Error creating student", error: err.message });
  }
});
 
// Read all records to verify changes
app.get("/students", async (req, res) => {
  const students = await Student.find();
  res.json({ message: "Students retrieved successfully", students });
});
 
// PUT: update student using USN in the URL
app.put("/students/:usn", async (req, res) => {
  try {
    const student = await Student.findOneAndUpdate(
      { usn: req.params.usn },
      req.body,
      { new: true, runValidators: true }
    );
 
    if (!student) return res.status(404).json({ message: "Student not found" });
 
    res.json({ message: "Student updated successfully", student });
  } catch (err) {
    res.status(500).json({ message: "Error updating student", error: err.message });
  }
});
 
// DELETE: delete student using USN in the URL
app.delete("/students/:usn", async (req, res) => {
  try {
    const student = await Student.findOneAndDelete({ usn: req.params.usn });
 
    if (!student) return res.status(404).json({ message: "Student not found" });
 
    res.json({ message: "Student deleted successfully", student });
  } catch (err) {
    res.status(500).json({ message: "Error deleting student", error: err.message });
  }
});
 
app.listen(3000, () => console.log("Server running at http://localhost:3000"));
Run and test in this order
node app.js
First create a student (if the USN does not already exist):
POST http://localhost:3000/students
{
  "name": "Rahul S",
  "usn": "4VV23CS007",
  "branch": "CSE",
  "semester": 5
}
Update the record:
PUT http://localhost:3000/students/4VV23CS007
Choose Body → raw → JSON:
{
  "name": "Rahul S",
  "usn": "4VV23CS007",
  "branch": "ISE",
  "semester": 6
}
Expected message: Student updated successfully.
Delete the record:
DELETE http://localhost:3000/students/4VV23CS007
No request body is needed. Expected message: Student deleted successfully.
Verify deletion using GET http://localhost:3000/students.
Why this works: :usn captures the USN from the URL as req.params.usn. findOneAndUpdate() locates and changes that student's document. findOneAndDelete() locates and removes it. The POST route is included to create a test record, and GET is included to verify the result.

 EXPERIMENT 8 – AUTHENTICATION WITH BCRYPT
Aim: Register a user with a hashed password and verify the password during login.
1. Create the project
mkdir Exp8
cd Exp8
npm init -y
npm install express mongoose bcryptjs
2. Files to create
•	app.js (user schema, database connection, register route, login route and server).
Code – app.js
const express = require("express");
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");
 
const app = express();
app.use(express.json());
 
mongoose.connect("mongodb://127.0.0.1:27017/authDB")
  .then(() => console.log("Connected to MongoDB"))
  .catch(err => console.log("MongoDB error:", err.message));
 
const User = mongoose.model("User", new mongoose.Schema({
  username: { type: String, required: true, unique: true },
  passwordHash: { type: String, required: true }
}));
 
// Register a new user
app.post("/auth/register", async (req, res) => {
  try {
    const { username, password } = req.body;
 
    const existingUser = await User.findOne({ username });
    if (existingUser) {
      return res.status(409).json({ message: "Username already exists" });
    }
 
    const passwordHash = await bcrypt.hash(password, 10);
    await User.create({ username, passwordHash });
 
    res.status(201).json({ message: "User registered successfully" });
  } catch (err) {
    res.status(500).json({ message: "Registration failed", error: err.message });
  }
});
 
// Login an existing user
app.post("/auth/login", async (req, res) => {
  try {
    const { username, password } = req.body;
    const user = await User.findOne({ username });
 
    if (!user || !(await bcrypt.compare(password, user.passwordHash))) {
      return res.status(401).json({ message: "Invalid username or password" });
    }
 
    res.status(200).json({ message: "Login successful" });
  } catch (err) {
    res.status(500).json({ message: "Login failed", error: err.message });
  }
});
 
app.listen(3000, () => console.log("Server running at http://localhost:3000"));
Run and test
node app.js
Wait for “Connected to MongoDB”.
1) Register – POST http://localhost:3000/auth/register
{
  "username": "rohith",
  "password": "rohith@123"
}
Expected response: User registered successfully.
2) Login with the correct password – POST http://localhost:3000/auth/login
{
  "username": "rohith",
  "password": "rohith@123"
}
Expected response: Login successful.
3) Login with a wrong password:
{
  "username": "rohith",
  "password": "wrong123"
}
Expected response: Invalid username or password.
Why this works: bcrypt.hash(password, 10) creates a one-way password hash before saving. The database stores passwordHash, not the original password. During login, bcrypt.compare() checks the entered password against the saved hash.

 COMMON ERRORS – QUICK FIXES
•	Cannot find module: check that the terminal is inside the correct experiment folder and that the required npm install command has completed.
•	Cannot find module './routes/...': this guide keeps each experiment in app.js, so make sure you are running the simplified app.js from this document, not mixing it with the old multi-file code.
•	MongoDB connection error: start MongoDB Community Server and check that Compass can connect to mongodb://127.0.0.1:27017.
•	EADDRINUSE / port 3000 already in use: stop the other running Node server with Ctrl + C, or change 3000 consistently in the app.
•	Duplicate key error: the USN in Experiments 6–7 and username in Experiment 8 must be unique. Use a new value or remove the old test document in Compass.
•	req.body is undefined: confirm app.use(express.json()) appears before the routes, and in Postman select Body → raw → JSON.
•	GET request in browser is fine for GET routes. For POST, PUT and DELETE use Postman.
Remember these core patterns
•	app.use(express.json()) – reads JSON request bodies into req.body.
•	app.get(path, handler) – handles a GET request.
•	app.post(path, handler) – handles a POST request.
•	app.put(path, handler) – handles an update request.
•	app.delete(path, handler) – handles a delete request.
•	req.params.id / req.params.usn – reads a value from the URL.
•	res.send() / res.json() – sends a response to the client.
•	mongoose.connect() – connects the app to MongoDB.
•	bcrypt.hash() – hashes a password; bcrypt.compare() – checks a password against its hash.
Source basis: Your supplied Experiment 4, 5, 6, 7 and 8 lab manuals. The code has been compressed into fewer files for easier execution; route paths and expected response messages have been retained where applicable. Experiment 7 includes POST/GET only to create and verify the records needed for UPDATE/DELETE.
