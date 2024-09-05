# *The schema and endpoints below currently do not display any of the future features planned*

![MVP of Lorebound (2)](https://github.com/user-attachments/assets/a5a0be50-d9e8-4a5e-9090-5d2f007519b6)

[DB Schema](https://dbdiagram.io/d/MVP-of-Lorebound-66d7821feef7e08f0e975668)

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

### Create a New Character (Delta Green specific)
* POST `/api/characters/deltagreen`
* Request Body: `{ "profession": "string", "employer": "string", "nationality": "string", "sex": "string", "age_dob": "string", "education_occupation_history": "string", "strength_score": "integer", "strength_x5": "integer", "strength_features": "string", "constitution_score": "integer", "constitution_x5": "integer", "constitution_features": "string", "dexterity_score": "integer", "dexterity_x5": "integer", "dexterity_features": "string", "intelligence_score": "integer", "intelligence_x5": "integer", "intelligence_features": "string", "power_score": "integer", "power_x5": "integer", "power_features": "string", "charisma_score": "integer", "charisma_x5": "integer", "charisma_features": "string", "hit_points_maximum": "integer", "hit_points_current": "integer", "willpower_points_maximum": "integer", "willpower_points_current": "integer", "sanity_points_maximum": "integer", "sanity_points_current": "integer", "breaking_point_maximum": "integer", "breaking_point_current": "integer", "physical_description": "string", "bonds": "string", "bonds_score": "integer", "motivations_mental_disorders": "string", "incidents_violence": "integer", "incidents_helplessness": "integer", "wounds_ailments": "string", "armor_gear": "string", "personal_details_notes": "string", "developments_home_family": "string", "special_training": "string", "skill_stat_used": "string" }`
* Response: `201 Created` on success, `400 Bad Request` on validation errors

### Get a list of characters for the logged-in user
* GET `/api/characters`
* Response: `200 OK` on success

### Get details of a specific character by id
* GET `/api/characters/:character_id`
* Response: `200 OK` on success

### Update a specific character (Delta Green specific)
* PUT `/api/characters/deltagreen/:character_id`
* Request Body: `{ "profession": "string", "employer": "string", "nationality": "string", "sex": "string", "age_dob": "string", "education_occupation_history": "string", "strength_score": "integer", "strength_x5": "integer", "strength_features": "string", "constitution_score": "integer", "constitution_x5": "integer", "constitution_features": "string", "dexterity_score": "integer", "dexterity_x5": "integer", "dexterity_features": "string", "intelligence_score": "integer", "intelligence_x5": "integer", "intelligence_features": "string", "power_score": "integer", "power_x5": "integer", "power_features": "string", "charisma_score": "integer", "charisma_x5": "integer", "charisma_features": "string", "hit_points_maximum": "integer", "hit_points_current": "integer", "willpower_points_maximum": "integer", "willpower_points_current": "integer", "sanity_points_maximum": "integer", "sanity_points_current": "integer", "breaking_point_maximum": "integer", "breaking_point_current": "integer", "physical_description": "string", "bonds": "string", "bonds_score": "integer", "motivations_mental_disorders": "string", "incidents_violence": "integer", "incidents_helplessness": "integer", "wounds_ailments": "string", "armor_gear": "string", "personal_details_notes": "string", "developments_home_family": "string", "special_training": "string", "skill_stat_used": "string" }`
* Response: `200 OK` on success, `400 Bad Request` on validation errors

### Delete a specific character
* DELETE `/api/characters/:character_id`
* Response: `200 OK` with JSON object `{ "message": "Successfully deleted" }`on success

## Character Skills Management

### Add a skill to a character
* POST `/api/characters/:character_id/skills`
* Request Body: `{ "skill_id": "integer", "skill_level": "integer" }`
* Response: `201 Created` on success,

### Get list of skills for a specific character
* GET `/api/characters/:character_id/skills`
* Response: `200 OK` on success

### Update a specific skill for a specific character
* PUT `/api/characters/:character_id/skills/:skill_id`
* Request Body: `{ "skill_level": "integer" }`
* Response: `200 OK` on success

### Delete a specific skill for a specific character
* DELETE `/api/characters/:character_id/skills/:skill_id`
* Response: `200 OK` with JSON object `{ "message": "Successfully deleted" }`on success

## Weapons Management

### Add a weapon to a character (Delta Green specific)
* POST `/api/characters/deltagreen/:character_id/weapons`
* Request Body: `{ "name": "string", "skill_percentage": "float", "base_range": "float", "damage": "float", "armor_piercing": "integer", "lethality": "float", "kill_radius": "float", "ammo": "integer" }`
* Response: `201 Created` on success

### Get list of all weapons for a specific character (Delta Green specific)
* GET `/api/characters/deltagreen/:character_id/weapons`
* Response: `200 OK` on success

### Update a specific weapon for a specific character (Delta Green specific)
* PUT `/api/characters/deltagreen/:character_id/weapons/:weapon_id`
* Request Body: `{ "name": "string", "skill_percentage": "float", "base_range": "float", "damage": "float", "armor_piercing": "integer", "lethality": "float", "kill_radius": "float", "ammo": "integer" }`
* Response: `200 OK` on success

### Delete a specific weapon for a specific character (Delta Green specific)
* DELETE `/api/characters/deltagreen/:character_id/weapons/:weapon_id`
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


