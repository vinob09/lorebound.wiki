# *The schema and endpoints below currently do not display any of the future features planned*

![Lorebound 2 Features (2)](https://github.com/user-attachments/assets/66f62e03-8b53-4c09-8887-116e16f47cbb)

[DB Schema ](https://dbdiagram.io/d/Lorebound-2-Features-66c577bba346f9518ca2bf43)

# API Backend Routes

This web app uses the following API routes to dynamically update the page to create a single-page-app-like feel for the user for specific features.

## User Management

### Get the Current User
* GET `/api/auth`
* Response: `200 OK` with a JSON object of `{ "id": "integer", "email": "string", "username": "string" }` on success

### Log In a User
* POST `/api/auth/login`
* Request Body: `{ "email": "string", "password": "string" }`
* Response: `200 OK` on success, `401 Unauthorized` on validation errors

### Log Out a User
* GET `/api/auth/logout`
* Response: `200 OK` on success

### Sign Up a New User
* POST `/api/auth/signup`
* Request Body: `{ "email": "string", "username": "string", "password": "string" }`
* Response: `201 Created` on success, `400 Bad Request` on validation errors

## Game Management

### Get all Games
* GET `/api/games`
* Response: `200 OK` on success

## CharacterSheets

### Create a New Character
* POST `/api/characters`
* Request Body: `{ "game_id": "integer", "character_name": "string", "background": "string", "strength": "integer", "constitution": "integer", "dexterity": "integer", "intelligence": "integer", "power": "integer", "charisma": "integer", "hit_points": "integer", "willpower_points": "integer", "sanity_points": "integer", "breaking_point": "integer", "distinguishing_features": "string", "motivations_mental_disorders": "string", "incidents_sanity_loss": "string", "physical_description": "string", "bonds": "string", "wounds": "string", "ailments": "string", "personal_details_notes": "string" }`
* Response: `201 Created` on success, `400 Bad Request` on validation errors

### Get a list of characters for the logged-in user
* GET `/api/characters`
* Response: `200 OK` on success

### Update a specific character
* PUT `/api/characters/:character_id`
* Request Body: `{ "game_id": "integer", "character_name": "string", "background": "string", "strength": "integer", "constitution": "integer", "dexterity": "integer", "intelligence": "integer", "power": "integer", "charisma": "integer", "hit_points": "integer", "willpower_points": "integer", "sanity_points": "integer", "breaking_point": "integer", "distinguishing_features": "string", "motivations_mental_disorders": "string", "incidents_sanity_loss": "string", "physical_description": "string", "bonds": "string", "wounds": "string", "ailments": "string", "personal_details_notes": "string" }`
* Response: `200 OK` on success, `400 Bad Request` on validation errors

### Delete a specific character
* DELETE `/api/characters/:character_id`
* Response: `200 OK` with JSON object `{ "message": "Successfully deleted" }`on success

## Character Skills Management

### Add a skill to a character
* POST `/api/characters/:character_id/skills`
* Request Body: `{ "skill_name": "string", "skill_level": "integer" }`
* Response: `201 Created` on success,

### Get list of skills for a specific character
* GET `/api/characters/:character_id/skills`
* Response: `200 OK` on success

### Update a specific skill for a specific character
* PUT `/api/characters/:character_id/skills/:skill_id`
* Request Body: `{ "skill_name": "string", "skill_level": "integer" }`
* Response: `200 OK` on success

### Delete a specific skill for a specific character
* DELETE `/api/characters/:character_id/skills/:skill_id`
* Response: `200 OK` with JSON object `{ "message": "Successfully deleted" }`on success

## Weapons and Armor Management

### Add a weapon to a character
* POST `/api/characters/:character_id/weapons`
* Request Body: `{ "weapon_name": "string", "dice_pool": "string", "damage": "string", "extra_damage": "string", "armor_piercing": "integer", "salvo": "integer", "range": "string", "traits": "string" }`
* Response: `201 Created` on success

### Get list of weapons for a specific character
* GET `/api/characters/:character_id/weapons`
* Response: `200 OK` on success

### Update a specific weapon for a specific character
* PUT `/api/characters/:character_id/weapons/:weapon_id`
* Request Body: `{ "weapon_name": "string", "dice_pool": "string", "damage": "string", "extra_damage": "string", "armor_piercing": "integer", "salvo": "integer", "range": "string", "traits": "string" }`
* Response: `200 OK` on success

### Delete a specific weapon for a specific character
* DELETE `/api/characters/:character_id/weapons/:weapon_id`
* Response: `200 OK` with JSON object `{ "message": "Successfully deleted" }`on success

### Add armor to a specific character
* POST `/api/characters/:character_id/armor`
* Request Body: `{ "armor_name": "string", "armor_rating": "integer", "traits": "string" }`
* Response: `201 Created` on success

### Get list of armor for a specific character
* GET `/api/characters/:character_id/armor`
* Response: `200 OK` on success

### Update specific armor for a specific character
* PUT `/api/characters/:character_id/armor/:armor_id`
* Request Body: `{ "armor_name": "string", "armor_rating": "integer", "traits": "string" }`
* Response: `200 OK` on success

### Delete specific armor for a specific character
* DELETE `/api/characters/:character_id/armor/:armor_id`
* Response: `200 OK` with JSON object `{ "message": "Successfully deleted" }`on success

## Grimoire Management

### Create a new note
* POST `/api/notes`
* Request Body: `{ "title": "string", "content": "text", "url": "string" }`
* Response: `201 Created` on success, `400 Bad Request` on validation errors

### Get list of notes for the logged-in user
* GET `/api/notes`
* Response: `200 OK` on success

### Get details of a specific note
* GET `/api/notes/:note_id`
* Response: `200 OK` on success

### Update a specific note
* PUT `/api/notes/:note_id`
* Request Body: `{ "title": "string", "content": "text", "url": "string" }`
* Response: `200 OK` on success, `400 Bad Request` on validation errors

### Delete a specific note
* DELETE `/api/notes/:note_id`
* Response: `200 OK` with JSON object `{ "message": "Successfully deleted" }`on success


