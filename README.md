# RESTful API CRUD Web Application

A RESTful web application built using **Node.js, Express.js, and EJS** that demonstrates the implementation of RESTful routing and CRUD (Create, Read, Update, Delete) operations.

This project was developed as a practical backend development project to understand how servers, routes, HTTP methods, middleware, dynamic templates, and RESTful APIs work together in a web application.

## 📌 About the Project

This application is a simple post-management system where users can create, view, edit, and delete posts.

Each post contains information such as a username and post content. Every post is assigned a unique ID using UUID, which allows the application to identify and manage individual posts.

The application uses **Express.js** as the backend framework and **EJS (Embedded JavaScript Templates)** for dynamically generating HTML pages.

The project demonstrates how a frontend form communicates with backend Express routes and how different HTTP methods are used to perform CRUD operations.

## 🚀 Features

- Create new posts
- View all posts
- View individual posts in detail
- Edit existing posts
- Delete posts
- Unique UUID for every post
- Dynamic HTML rendering using EJS
- RESTful routing
- Express.js middleware
- Form data handling
- Method Override for PUT and DELETE requests
- Static CSS files
- Redirects after CRUD operations
- Dynamic route parameters

## 🛠️ Technologies Used

- **Node.js** – JavaScript runtime environment
- **Express.js** – Backend web framework
- **EJS** – Server-side templating engine
- **JavaScript** – Programming language
- **HTML** – Page structure
- **CSS** – Styling
- **UUID** – Generating unique post IDs
- **Method Override** – Supporting PUT and DELETE methods through HTML forms
- **Git & GitHub** – Version control and project hosting

## 📂 Project Structure

    Rest_Class/
    │
    ├── node_modules/
    │
    ├── public/
    │   └── style.css
    │
    ├── views/
    │   ├── edit.ejs
    │   ├── index.ejs
    │   ├── new.ejs
    │   └── show.ejs
    │
    ├── .gitignore
    ├── index.js
    ├── package.json
    ├── package-lock.json
    └── README.md

## 🔄 CRUD Operations

The main purpose of this project is to understand CRUD operations.

### 1. Create

A user can create a new post by submitting a form.

The server receives the form data and creates a new post with a unique UUID.

Example route:

    POST /posts

The new post is then added to the posts collection.

### 2. Read

The application provides routes to display posts.

To view all posts:

    GET /posts

To view a particular post:

    GET /posts/:id

The `:id` is a dynamic route parameter that identifies a specific post.

### 3. Update

Users can edit an existing post.

Example route:

    PUT /posts/:id

Since normal HTML forms do not directly support PUT requests, **Method Override** is used to send the request through a POST form and convert it into a PUT request.

### 4. Delete

Users can delete an existing post.

Example route:

    DELETE /posts/:id

Method Override is also used here because standard HTML forms support only GET and POST methods.

## 🌐 RESTful Routes

The project follows RESTful routing principles.

| HTTP Method | Route | Purpose |
|-------------|-------|---------|
| GET | `/posts` | Display all posts |
| GET | `/posts/new` | Display form to create a post |
| POST | `/posts` | Create a new post |
| GET | `/posts/:id` | Display a specific post |
| GET | `/posts/:id/edit` | Display edit form |
| PUT | `/posts/:id` | Update a post |
| DELETE | `/posts/:id` | Delete a post |

## 🎨 EJS Templates

EJS is used to dynamically generate HTML pages from the server.

The project contains different EJS files for different purposes.

### index.ejs

Displays all available posts.

### new.ejs

Contains the form used to create a new post.

### show.ejs

Displays complete information about a particular post.

### edit.ejs

Contains the form used to edit an existing post.

EJS allows JavaScript data from the Express server to be inserted dynamically into HTML.

For example:

    <%= post.username %>

This displays the username stored inside the post object.

## 🔀 Express Routing

Express.js is responsible for handling different HTTP requests.

The application uses routes such as:

    app.get()
    app.post()
    app.put()
    app.delete()

Each route performs a specific operation depending on the HTTP method and URL.

Dynamic route parameters are also used:

    /posts/:id

The ID can then be accessed using:

    req.params.id

This allows the server to determine which post the user wants to view, edit, or delete.

## 🧩 Middleware

The application uses Express middleware to process incoming requests.

For handling URL-encoded form data:

    app.use(express.urlencoded({ extended: true }));

For handling JSON data:

    app.use(express.json());

Static files such as CSS are served using:

    app.use(express.static(...));

Method Override is used to support PUT and DELETE requests from HTML forms.

## 🔑 UUID

Each post is assigned a unique identifier using the UUID package.

For example:

    bda0b286-df30-46e4-9025-4814062904e4

This unique ID is used to identify individual posts.

For example:

    /posts/bda0b286-df30-46e4-9025-4814062904e4

The server uses this ID to find the correct post before displaying, updating, or deleting it.

## 🔄 Redirects

After performing operations such as creating, editing, or deleting a post, the server redirects the user to another page.

For example:

    res.redirect("/posts");

This prevents the user from remaining on the form submission page and allows the updated list of posts to be displayed.

## 📄 Method Override

HTML forms traditionally support only:

    GET
    POST

However, RESTful applications also use:

    PUT
    DELETE

Therefore, this project uses Method Override.

For example, a form can send:

    POST /posts/:id?_method=DELETE

Method Override converts this into:

    DELETE /posts/:id

This allows the application to follow RESTful routing principles while still using HTML forms.

## 📦 Installation

To run this project locally, first clone the repository:

    git clone <YOUR_GITHUB_REPOSITORY_URL>

Move into the project directory:

    cd Rest_Class

Install the required dependencies:

    npm install

Start the server:

    node index.js

The application will then run on the configured port.

Open the application in your browser using:

    http://localhost:8080

## 💻 How the Application Works

The basic flow of the application is:

    User
      ↓
    Browser
      ↓
    HTTP Request
      ↓
    Express.js Route
      ↓
    Middleware
      ↓
    CRUD Operation
      ↓
    EJS Template
      ↓
    HTML Response
      ↓
    Browser

For example, when a user creates a post:

    User fills the form
          ↓
    POST /posts
          ↓
    Express receives request
          ↓
    req.body contains form data
          ↓
    New UUID is generated
          ↓
    Post is added
          ↓
    User is redirected
          ↓
    Updated posts are displayed

## 📚 Concepts Learned

Through this project, I practiced and implemented several important backend development concepts:

- Node.js
- Express.js
- RESTful APIs
- CRUD operations
- HTTP methods
- Express routing
- Dynamic route parameters
- Request parameters
- Request body
- Middleware
- EJS templating
- Server-side rendering
- Static files
- HTML forms
- Method Override
- UUID
- Redirects
- Git
- GitHub
- npm and package management

## 🎯 Purpose of the Project

The main purpose of this project was to gain practical experience with backend development using Node.js and Express.js.

Instead of only learning the theoretical concepts of REST APIs and CRUD operations, this project implements them in a working application.

It helped me understand how a browser sends requests to a backend server, how Express processes those requests, how data is manipulated, and how the server sends dynamically generated HTML back to the browser.

## 🔮 Future Improvements

The current application stores posts in memory. Therefore, the data will not persist after the server is restarted.

Some possible future improvements include:

- Add MongoDB database
- Add Mongoose
- Add user authentication
- Add login and registration
- Add password hashing
- Add JWT authentication
- Add validation
- Add error handling
- Add search functionality
- Add pagination
- Improve UI design
- Deploy the application online
- Create a separate React frontend
- Build a complete MERN stack version

## 👨‍💻 Author

**Bharath Katta**

This project was created as part of my journey in learning **Backend Development, Node.js, Express.js, RESTful APIs, and the MERN Stack**.

---

⭐ If you found this project useful, feel free to star the repository!
