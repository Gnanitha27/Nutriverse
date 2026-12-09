Nutriverse – Personalized Recipe Discovery Platform

Nutriverse is a web-based recipe discovery and meal-planning platform designed to help users find recipes based on their food preferences, dietary requirements, and available ingredients.

✨ Features

Personalized Recipe Discovery: Discover recipes based on dietary preferences and favorite cuisines.

Ingredient Matching: Find recipes using available ingredients.

Meal-Time Filtering: Explore recipes suitable for different meal times.

Allergen Exclusion: Filter out recipes containing selected allergens.

Recipe Collections: Organize and save recipes.

Meal Planning: Plan meals through the platform.

Cooking Tips: Access useful cooking tips and food-related information.

User Profiles: Manage personal preferences and account details.

🛠️ Tech Stack

Frontend: HTML, CSS, JavaScript, Bootstrap

Backend: Node.js, Express.js

Database: MySQL

Version Control: Git and GitHub

📁 Project Structure

Nutriverse/
├── backend/
│   ├── routes/
│   ├── db.js
│   └── server.js
├── database/
│   ├── schema.sql
│   └── recipe_data.sql
└── frontend/
    ├── index.html
    ├── login.html
    ├── profile.html
    ├── planner.html
    └── style.css

⚙️ Setup Instructions

1. Clone the repository

git clone https://github.com/Gnanitha27/Nutriverse.git
cd Nutriverse

2. Install backend dependencies

cd backend
npm install

3. Configure environment variables

Create a .env file inside the backend folder using the following variables:

DB_HOST=your_database_host
DB_PORT=your_database_port
DB_NAME=nutriverse
DB_USER=your_database_username
DB_PASS=your_database_password
PORT=5000

Use your own database credentials. Never upload your actual .env file to GitHub.

4. Start the backend

npm run dev

5. Run the frontend

Open another terminal:

cd frontend
npm install
npm start

🎯 Project Objective

The goal of Nutriverse is to make recipe discovery more convenient and personalized by combining ingredient matching, dietary preferences, cuisine preferences, and meal planning in one platform.

👩‍💻 Development

Developed as a collaborative academic project using web development technologies and database integration.

📌 Repository
GitHub-Nutriverse


