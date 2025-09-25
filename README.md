Perya Shot

🎯 About the Game
Perya Shot is a web-based carnival shooting game inspired by the traditional "Perya" (Philippine carnival). The game challenges players to shoot at moving cans to earn points and climb the leaderboard.

This project is built with a simple HTML/CSS/JavaScript frontend and a Node.js/Express backend with a MySQL database.

✨ Features

User Authentication: Secure user login and registration system.

Player Profiles: Users can update their username, email, and profile picture.

Dynamic Gameplay: A responsive shooting game where players aim and shoot at moving targets.

Leaderboard: Track and display the top 10 player scores, showcasing who has the best aim.

Data-Driven: User and score data are stored persistently in a MySQL database.

🛠️ Technologies Used

Frontend
HTML5: For the game's structure.

CSS3: For styling and visual design.

JavaScript: For game logic, user interactions, and API calls.

Backend
Node.js: The runtime environment for the server.

Express.js: A web framework for handling API routes.

MySQL: The relational database for storing user and game data.

mysql2: A MySQL client for Node.js.

bcryptjs: For hashing and securing user passwords.

cors: To enable Cross-Origin Resource Sharing.

🚀 Getting Started
Follow these steps to set up and run the project locally.

Prerequisites
You'll need to have the following installed on your machine:

Node.js (which includes npm)

MySQL

1. Database Setup
First, you need to set up the MySQL database.

Open your MySQL client (e.g., MySQL Workbench, DBeaver, or the command line).

Create a new database named perya_shot.

Create the necessary tables with the following SQL schema:

SQL

-- Users table
CREATE TABLE users (
    user_id INT AUTO_INCREMENT PRIMARY KEY,
    username VARCHAR(255) NOT NULL UNIQUE,
    email VARCHAR(255) NOT NULL UNIQUE,
    password VARCHAR(255) NOT NULL,
    profile_pic_url VARCHAR(255)
);

-- Scores table
CREATE TABLE scores (
    score_id INT AUTO_INCREMENT PRIMARY KEY,
    user_id INT,
    score INT NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
    FOREIGN KEY (user_id) REFERENCES users(user_id) ON DELETE CASCADE
);
Update the MySQL connection details in server.js if needed (e.g., change user, password, or database).

2. Backend Installation
Navigate to the project's root directory in your terminal.

Install the required Node.js packages by running:

Bash

npm install
Start the backend server:

Bash

node server.js
The server should now be running on http://localhost:3000.

3. Frontend
The frontend consists of static HTML, CSS, and JavaScript files.

Simply open the index.html file in your web browser.

The game's scripts will automatically connect to the backend server running at http://localhost:3000.

Now you can register a new account and start playing!

📂 Project Structure

index.html: The login and registration page.

game.html: The main game page.

server.js: The backend application, including API routes and database logic.

package.json: Lists the project's dependencies and scripts.

img/: (Presumed) Directory for background images and other assets.

📝 Author

This project was developed by a passionate developer.

