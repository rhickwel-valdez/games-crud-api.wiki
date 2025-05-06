# PHP MongoDB CRUD APP - Games
**Description:** This wiki documents a simple PHP CRUD application using MongoDB for managing a list of games. The API is tested using Postman.
* **Entity:** `games`
* **Database:** `gamesDB`
* **Collections:** `games`

## 📁 Project Structure
├── db.php  
├── create.php  
├── read.php  
├── update.php  
├── delete.php  
├── composer.json  
├── composer.lock  
└── vendor/ (after running composer install)  

## ⚙️ Setup Instructions
1. Install Composer & MongoDB PHP Library: `composer require mongodb/mongodb`  
2. Start MongoDB locally: `mongod`
3. Run PHP server: `php -S localhost:8000`
4. Ensure the following files exist: 
   * db.php
   * create.php
   * read.php
   * update.php
   * delete.php

## 📄 CRUD Endpoints
| Method | Endpoint    | Description    |
|--------|-------------|----------------|
| POST   | /create.php | Add a new game |
| GET    | /read.php   | Read all games |
| PUT    | /update.php | Update a game  |
| DELETE | /delete.php | Delete a game  |

## 📃 Sample Game Document
`{"title": "Minecraft", "genre": "Sandbox", "releaseYear": 2011, "platform": "Multi-platform" }`



