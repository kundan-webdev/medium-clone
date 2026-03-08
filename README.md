# Medium clone - complete full stack application

This clone is made with React, Node, Express, Typescript and MongoDB.

<img src="./screenshots/screely-home.png">

## Prerequisites

Make sure you have installed all of the following prerequisites on your development machine:

- Git - [Download & Install Git](https://git-scm.com/downloads). OSX and Linux machines typically have this already installed.
- Node.js - [Download & Install Node.js](https://nodejs.org/en/download/) and the npm package manager. If you encounter any problems, you can also use this [GitHub Gist](https://gist.github.com/isaacs/579814) to install Node.js.

## Cloning The GitHub Repository

The recommended way to get Medium-clone clone is to use git to directly clone the repository:

```bash
$ git clone https://github.com/kundan_webdev/Medium-clone.git
```

## Environment variables React setup

create .env file in client/

```
VITE_API_URL=http://localhost:8000
```

## Environment variables Node setup

create .env file in server/

```
PORT=8000
MONGO_URI=mongodb://0.0.0.0:27017/medium
JWT_SECRET= {JWT_SECRET}
JWT_REFRESH_SECRET= {JWT_REFRESH_SECRET}
DEV=true
```

## Running Your Application

open terminal/bash in this repo and enter below commands to start the application

&#8594; To start the server

```bash
$ cd server
$ npm run dev
```

&#8594; To start the client app

```bash
$ cd client
$ npm run dev
```

- Your client application should run on port 5137 with the _development_ environment configuration, so in your browser just go to [http://localhost:5173](http://localhost:5173)

- Your server application should run on port 8000, so in your browser just go to [http://localhost:8000](http://localhost:8000)

### Overview

<img src="./screenshots/screely-home-dark.png">
<img src="./screenshots/screely-post-dark.png">

## Frontend Implementation

The frontend of this Medium Clone project is developed using **React.js** and **Tailwind CSS** to create a responsive and scalable user interface.

Key frontend features include:

- Responsive navigation bar
- Article feed layout
- User authentication UI
- Reusable UI components
- Mobile, tablet, and desktop responsiveness

Component structure:

client/src/components
- Navbar
- ArticleCard
- Footer
- UserProfile

The frontend communicates with backend APIs to fetch and display articles and user data.

---

## Backend Overview

The backend of the Medium Clone application is built using **Node.js, Express.js, and MongoDB**.

Backend responsibilities include:

- User authentication
- Article creation and editing
- Comment management
- API endpoints for frontend communication
- Database operations

Example API endpoints:

GET /api/articles  
POST /api/articles  
POST /api/auth/login  

---

## Future Improvements

Possible enhancements for the project include:

- Dark mode UI
- Article recommendation system
- Bookmark feature
- User profile dashboard
- Notification system