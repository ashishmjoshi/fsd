FSD Lab Guide: Express.js Experiments 4 to 8
Bare-minimum versions for easy memorizing
Each experiment is one app.js. Run one at a time on port 3000. Node.js and node_modules are needed. For Exp 6-8,
MongoDB must be running locally.
Global setup- Open VS Code, then Terminal in the experiment folder.- Run: node app.js- Postman: pick POST/GET/PUT/DELETE, Body -> raw -> JSON where noted.- If port 3000 is busy: Ctrl+C in the old terminal or kill the node process.- Thunder Client (VS Code) works offline for localhost if Postman fails.
The 5-step pattern (same in every experiment)- 1. Import express (and mongoose / bcryptjs / express-validator if needed)- 2. Setup: app = express(); app.use(express.json());- 3. Connect to MongoDB (Exp 6-8 only)- 4. Model (schema, then mongoose.model) (Exp 6-8 only)- 5. Routes, then app.listen(3000)
Universal add-backs
If the exam wants error handling, wrap each async route body in try/catch:
try { ... } catch (err) { res.status(500).json({ error: err.message }) }
For a 404 after findOneAndUpdate / findOneAndDelete:
if (!student) return res.status(404).json({ message: "Student not found" });
Page 1
Experiment 4 - Hierarchical Routing
Aim: Nested routes for college students, profile, and marks with logger middleware.
Folder: exp4_routing_new
Prerequisites: Node.js. No MongoDB. No Postman required (browser GET is enough).
How to run- cd "FSD Programs\FSD Programs\exp4_routing_new"- node app.js- Leave terminal open. Stop with Ctrl+C when done.
Testing (Postman / browser / Compass)- http://localhost:3000/college/students -> Student Home Page- http://localhost:3000/college/students/profile/view -> Student Profile View Page- http://localhost:3000/college/students/profile/123 -> Student Profile ID: 123- http://localhost:3000/college/marks/view -> Student Marks View Page- http://localhost:3000/college/marks/123 -> Marks of Student ID: 123- Terminal shows Method and URL for /college/students routes (logger).
app.js (bare minimum code)





const express = require("express");
const app = express();
const logger = (req, res, next) => {
  console.log("Method:", req.method, "URL:", req.url);
  next();
};
app.use("/college/students", logger);
app.get("/college/students", (req, res) => res.send("Student Home Page"));
app.get("/college/students/profile/view", (req, res) => res.send("Student Profile View Page"));
app.get("/college/students/profile/:id", (req, res) => res.send("Student Profile ID: " + req.params.id));
app.get("/college/marks/view", (req, res) => res.send("Student Marks View Page"));
app.get("/college/marks/:id", (req, res) => res.send("Marks of Student ID: " + req.params.id));
app.listen(3000);






Things to remember- next() is essential. Without it the request hangs after logging.- The logger only runs for paths starting with /college/students. The /college/marks routes are not logged.- Inside app.use('/college/students', ...), req.url has the mount path stripped. Visiting /college/students/profile/view logs
/profile/view (common viva question).- /profile/view must come before /profile/:id, otherwise :id matches 'view'. Same for /marks/view and /marks/:id.
Add back only if the exam asks
If the exam expects two separate log lines, split the logger's console.log:
console.log("Method:", req.method);
console.log("URL:", req.url);
Page 2
Experiment 5 - Request Validation (express-validator)
Aim: Validate name, email, and age (18+) on POST /user/register.
Folder: exp5_validation
Prerequisites: Node.js. Postman Desktop or Thunder Client (JSON body). No MongoDB.
How to run- cd "FSD Programs\FSD Programs\exp5_validation"- node app.js
Testing (Postman / browser / Compass)- Postman: POST http://localhost:3000/user/register, Body -> raw -> JSON- Valid: {"name":"John","email":"john@gmail.com","age":25} -> Validation Successful- Invalid: {"name":"","email":"abc","age":15} -> 400 with the three error messages- Wi-Fi not needed for localhost. Server must show running on port 3000.
app.js (bare minimum code)








const express = require("express");
const { body, validationResult } = require("express-validator");
const app = express();
app.use(express.json());
app.post("/user/register", [
  body("name").notEmpty().withMessage("Name is required"),
  body("email").isEmail().withMessage("Invalid email format"),
  body("age").isInt({ min: 18 }).withMessage("Age must be at least 18"),
], (req, res) => {
  const errors = validationResult(req);
  if (!errors.isEmpty()) return res.status(400).json({ errors: errors.array() });
  res.send("Validation Successful");
});
app.listen(3000);





Things to remember- Validators go in an array BEFORE the handler. They collect errors but do not stop the request. The handler checks
validationResult(req).- express.json() is required, or req.body is undefined and every field fails.- isInt({ min: 18 }) checks both integer and at least 18.- withMessage() applies to the rule right before it, so it comes after each rule.
Page 3
Experiment 6 - MongoDB POST and GET (Students)
Aim: Create and read student records using Mongoose.
Folder: exp6_student_collection
Prerequisites: MongoDB Community Server running on 127.0.0.1:27017. Compass optional.
How to run- Start MongoDB service (or mongod).- cd "FSD Programs\FSD Programs\exp6_student_collection"- node app.js
Testing (Postman / browser / Compass)- POST http://localhost:3000/students- JSON: {"name":"Rahul S","usn":"4VV23CS007","branch":"CSE","semester":5}- GET http://localhost:3000/students -> students array- Compass: mongodb://127.0.0.1:27017, database studentDB, collection students
app.js (bare minimum code)







const express = require("express");
const mongoose = require("mongoose");
const app = express();
app.use(express.json());
mongoose.connect("mongodb://127.0.0.1:27017/studentDB");
const Student = mongoose.model("Student", new mongoose.Schema({
  name: String, usn: { type: String, unique: true }, branch: String, semester: Number
}));
app.post("/students", async (req, res) => res.status(201).json(await Student.create(req.body)));
app.get("/students", async (req, res) => res.json(await Student.find()));
app.listen(3000);





Things to remember- POST uses Student.create(req.body). GET uses Student.find().- Without try/catch, a failed request (like a duplicate USN) will not return a clean error message.- The full version adds required: true on each field, success messages, and console logs.
Add back only if the exam asks
Full schema with validation:
name: { type: String, required: true },
usn: { type: String, required: true, unique: true },
branch: { type: String, required: true },
semester: { type: Number, required: true }
Success messages and connection logs:
mongoose.connect(url).then(() => console.log("Connected to MongoDB"))
  .catch((err) => console.log("MongoDB error:", err.message));
Page 4
Experiment 7 - MongoDB PUT and DELETE (Students)
Aim: Update and delete students by USN; includes POST/GET for testing.
Folder: exp7_student_collection
Prerequisites: Same MongoDB setup as Experiment 6 (studentDB).
How to run- Start MongoDB.- cd "FSD Programs\FSD Programs\exp7_student_collection"- node app.js
Testing (Postman / browser / Compass)- 1) POST http://localhost:3000/students (create student if USN does not exist)- 2) PUT http://localhost:3000/students/4VV23CS007- Body: {"name":"Rahul S","usn":"4VV23CS007","branch":"ISE","semester":6}- 3) DELETE http://localhost:3000/students/4VV23CS007 (no body)- 4) GET http://localhost:3000/students to verify
app.js (bare minimum code)






const express = require("express");
const mongoose = require("mongoose");
const app = express();
app.use(express.json());
mongoose.connect("mongodb://127.0.0.1:27017/studentDB");
const Student = mongoose.model("Student", new mongoose.Schema({
  name: String, usn: { type: String, unique: true }, branch: String, semester: Number
}));
app.post("/students", async (req, res) => res.status(201).json(await Student.create(req.body)));
app.get("/students", async (req, res) => res.json(await Student.find()));
app.put("/students/:usn", async (req, res) =>
  res.json(await Student.findOneAndUpdate({ usn: req.params.usn }, req.body, { returnDocument: "after" })));
app.delete("/students/:usn", async (req, res) =>
  res.json(await Student.findOneAndDelete({ usn: req.params.usn })));
app.listen(3000);









Things to remember- POST: Student.create(req.body)- GET: Student.find()- PUT: Student.findOneAndUpdate({ usn: req.params.usn }, req.body, { returnDocument: 'after' })- DELETE: Student.findOneAndDelete({ usn: req.params.usn })- returnDocument: 'after' returns the updated student instead of the old one. Older notes use { new: true }, which now
gives a deprecation warning but works the same.- :usn in the route is read with req.params.usn.- Both PUT and DELETE return null if the USN does not exist (the full version returns a 404).
Add back only if the exam asks
To also run validators on update, use:
{ returnDocument: "after", runValidators: true }
Page 5
Experiment 8 - Authentication (bcrypt)
Aim: Register and login with bcrypt-hashed passwords in MongoDB.
Folder: exp8_authentication
Prerequisites: MongoDB running. Database authDB is created on first use.
How to run- Start MongoDB.- cd "FSD Programs\FSD Programs\exp8_authentication"- node app.js
Testing (Postman / browser / Compass)- POST http://localhost:3000/auth/register- JSON: {"username":"rohith","password":"rohith@123"} -> User registered successfully- POST http://localhost:3000/auth/login (same JSON) -> Login successful- Wrong password -> Invalid username or password (401)- Duplicate username on register -> Username already exists (409) in the full version
app.js (bare minimum code)





const express = require("express");
const mongoose = require("mongoose");
const bcrypt = require("bcryptjs");
const app = express();
app.use(express.json());
mongoose.connect("mongodb://127.0.0.1:27017/authDB");
const User = mongoose.model("User", new mongoose.Schema({
  username: { type: String, unique: true },
  passwordHash: String
}));
app.post("/auth/register", async (req, res) => {
  const { username, password } = req.body;
  const passwordHash = await bcrypt.hash(password, 10);
  await User.create({ username, passwordHash });
  res.status(201).send("User registered successfully");
});
app.post("/auth/login", async (req, res) => {
  const { username, password } = req.body;
  const user = await User.findOne({ username });
  if (!user || !(await bcrypt.compare(password, user.passwordHash)))
    return res.status(401).send("Invalid username or password");
  res.send("Login successful");
});
app.listen(3000);








Things to remember- Register never saves the real password. It saves the hash: bcrypt.hash(password, 10).- Login cannot un-hash. bcrypt.compare(password, user.passwordHash) hashes the typed password again and
compares.- 10 is the salt rounds (how slow and strong the hash is).- !user || !(await bcrypt.compare(...)): if the user does not exist, compare never runs on undefined.- Same message for wrong username and wrong password on purpose, so attackers cannot tell which was wrong.- bcrypt.hash and bcrypt.compare return promises, so they need await.- unique: true on username stops duplicates, but without try/catch a duplicate makes the request hang.
Add back only if the exam asks
Duplicate username check (409). Add inside register, before hashing:
if (await User.findOne({ username })) return res.status(409).send("Username already exists");
try/catch around each route body:
Page 6
try { ... } catch (err) { res.status(500).json({ error: err.message }) }
Page 7
