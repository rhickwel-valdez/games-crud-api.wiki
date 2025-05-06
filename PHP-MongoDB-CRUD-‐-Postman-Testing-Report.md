## Overview
This document shows the test results of CRUD operations for the games entity using Postman.

## 🔍 Test Cases
1. Display Games
    * Endpoint: `GET http://localhost/games-crud-app/read.php`
    * Output: `[{"_id":{"$oid":"68185ecf0a53c9c298b71237"},"title":"Terraria Updated","genre":"Sandbox \/
Adventure","releaseYear":2011,"platform":"PC, Console,
Mobile"},{"_id":{"$oid":"68185ecf0a53c9c298b71238"},"title":"Minecraft","genre":"Sandbox","releaseYear":2011,"platform":"Multi-platform"},{"_id":{"$oid":"68185ecf0a53c9c298b71239"},"title":"Valorant","genre":"First-person
shooter","releaseYear":2020,"platform":"PC"},{"_id":{"$oid":"68185ecf0a53c9c298b7123a"},"title":"League of
Legends","genre":"MOBA","releaseYear":2009,"platform":"PC"},{"_id":{"$oid":"68185ecf0a53c9c298b7123b"},"title":"Genshin
Impact","genre":"Action RPG","releaseYear":2020,"platform":"PC, Mobile, PlayStation"}]`
2. Create a Game
    * Endpoint: `POST http://localhost/games-crud-app/create.php`
    * Body: `{ "title": "The Witcher 3", "genre": "RPG", "releaseYear": 2015, "platform": "PC, Console" }`
    * Output: `{"message":"Game added","id":{"$oid":"6819bbcf83a9961f39016d55"}}`
3. Update a Game
    * Endpoint: `PUT http://localhost/games-crud-app/update.php`
    * Body: `{ "_id": "68185ecf0a53c9c298b71238", "title": "Minecraft Updated", "genre": "Sandbox", "releaseYear": 2011, "platform": "Multi-platform" }`
    * Output: `{"message":"Game updated"}`
4. Delete a Game
    * Endpoint: `DELETE http://localhost/games-crud-app/delete.php`
    * Body: `{ "_id": "68185ecf0a53c9c298b71238" }`
    * Output: `{"message":"Game deleted"}`



