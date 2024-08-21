# Account Management
### User Registration
* As an unregistered and unauthorized user, I want to create an account so that I may log in and access the site's features tailored to my preferences.
* When I am on the `/signup` page, I can enter in my email, username and password on a well-laid out form. 
* When I enter in invalid data, I should be informed as to to which fields need to be re-populated. 

### Login
* As a registered and unauthorized user, I want to log in with my account credentials to access my saved character sheets, notes and other personalized data.
* When I am on the `/login` page, I can enter in my email, username and password on a well-laid out form. 
* When I enter in invalid data, I should be informed as to to which fields need to be re-populated. 
	
### Logout
* As a logged-in user, I want to log out from any page of the application and be returned to the home page for security and ease of use.

### Demo User
* As an unauthorized and unregistered user, I can log in as a Demo User so that I can explore the website's features without having to create an account first.
* I can use the Demo account from either the `/login` or `/signup` pages, with an easy to find button. 

# Character Sheets
### Create Character Sheets
* As a logged in user, I want to create new character sheets by filling out a detailed form for the Delta Green campaign.
	* Future Feature: the layout and design vary based on the TTRPG (e.g. D&D, Warhammer 40,000, Delta Green).
* When I am on the `/new-character` page, I can enter in character information such as skills and equipment information, that is dependent on the game system being used.
* When I enter in invalid data, I should be informed as to to which fields need to be re-populated. 

### View Character Sheets
* As a user, I want to view a list of all my character sheets, presented in an organized manner so I can quickly find and access them.
* When I am on the `/characters` page, I can view all of my existing character sheets in the database. 

### Detailed Character Information
* As a user, I want to click on a character sheet to view detailed information, including stats, background, equipment and abilities with a visually engaging design.
* When I am on the `/characters/:character_id` page, I can view the content of a specific character sheet. 

### Edit Character Sheets
* As a user, I want to edit my existing character sheets to update details, stats or equipment as my character progresses in a game.
* When I am on the `/characters/:character_id` page and click the "Edit" button, the form should become editable.
	* The fields on the form in "Edit" mode should be pre-populated with the current data, and should allow me to make changes directly in those fields. 
* When I enter in invalid data, I should be informed as to to which fields need to be re-populated. 
 
### Delete Character Sheets
* As a user, I want to delete any of my character sheets, with confirmation steps to prevent accidental deletion and data loss.
* When I am on the `/characters/:character_id` page and click the "Delete" button, a confirmation pop up should appear asking to confirm the deletion of the character sheet.

### Character Sheet Export 
* As a user, I want to be able to reuse or share my character sheet with others as a PDF export.
* When I am on the `/characters/:character_id` page and click the "Export" button, a popup will appear.
	* The popup will include a button that, when clicked, will package the character sheet into a PDF that can be saved and downloaded. 

# Grimoires
### Create Notes
* As a user, I want to create notes organized into sections, such as session notes or lore entries, with the ability to upload images to enhance the storytelling and world-building experience of that character.
* When I am on the `/new-note` page, I can enter in a title and description for my new note. I can also enter in text content, and will have the ability to upload images within that content. 
* When I enter in invalid data, I should be informed as to to which fields need to be re-populated. 

### View Notes
* As a user, I want to view a list of all my notes, organized by section or category, so I can easily navigate through them.
* When I am on the `/notes` page, I can view the last 10 notes I have written. 

### Search and Filter Notes
* As a user, I want to search and filter my notes by keywords, enabling me to quickly find specific information or entries.
* When I type in the first 3 letters of a note I am looking for, the search should return results underneath the search bar that matches the keywords of the note's title. When I click on one of the results, it should take me to a detailed view of the note. 

### Edit Notes
* As a user, I want to edit any of my notes to refine the content as the game or story evolves.
* When I am on the `/notes/:note_id` page and click the "Edit" button, the form should become editable.
	* The fields on the form in "Edit" mode should be pre-populated with the current data, and should allow me to make changes directly in those fields. 
* When I enter in invalid data, I should be informed as to to which fields need to be re-populated. 

### Delete Notes
* As a user, I want to delete any of my notes, with confirmation steps to ensure I do not accidentally lose important information.
* When I am on the `/notes/:note_id` page and click the "Delete" button, a confirmation pop up should appear asking to confirm the deletion of the note.

# Future Feature: Dungeon Master (DM)
### Create NPC Sheets
* As a DM, I want to create character sheets similar to players, but specifically tailored for NPCs, to help manage encounters and story elements.
* When I am on the `/new-character` page, I can enter in character information such as skills and equipment information, that is dependent on the game system being used.
* When I enter in invalid data, I should be informed as to to which fields need to be re-populated. 

### Create Interactive Maps
* As a DM, I want to create interactive maps when uploading an image, allowing me to mark and interact with points of interest relevant to the campaign.
* When I am on the `/new-map` page, I can upload an image url to be saved.
* When I enter in invalid data, I should be informed that the image url needs to end in a proper format (e.g. "jpg", "jpeg" or "png").

### View NPC Sheets and Maps
* As a DM, I want to view all NPC sheets and access the interactive maps I have created to oversee the progress and logistics of the campaign.
* When I am on the `/campaigns` page, I can view all NPC character sheets I have created, as well as any maps clearly laid-out. 

### Update NPC Sheets
* As a DM, I want to update NPC sheets as the story evolves to reflect changes in their stats, equipment or role in the campaign.
* When I am on the `/characters/:character_id` page and click the "Edit" button, the form should become editable.
	* The fields on the form in "Edit" mode should be pre-populated with the current data, and should allow me to make changes directly in those fields. 
* When I enter in invalid data, I should be informed as to to which fields need to be re-populated. 

### Update Map Markers
* As a DM, I want to update map markers on the interactive map to reflect new information or changes in the game world.
* When I am on the `/maps/:map_id` page and click the "Edit" button, the map should become editable and I can edit any markers.

### Delete NPC Sheets
* As a DM, I want to delete NPC sheets, with confirmation steps to prevent accidental loss of critical information.
* When I am on the `/characters/:character_id` page and click the "Delete" button, a confirmation pop up should appear asking to confirm the deletion of the NPC sheet.

### Delete Map Markers
* As a DM, I want to delete map markers, with confirmation steps to ensure I do not accidentally remove important locations or notes.
* When I am on the `/maps/:map_id` page and click the "Delete" button, a confirmation pop up should appear asking to confirm the deletion of the map.

# Future Feature: Dice Rolling Chat
### Send Messages and Dice Rolls
* As an authorized and registered user, I want to send chat messages, including dice roll commands, so that I can interact with other players and handle in-game mechanics in real-time.
* From the chat box component, I can either send a regular chat text message for other players to view, or use any dice roll commands (e.g. /roll 1d20)

### View Chat History and Dice Rolls
* As an authorized and registered user, I want to view chat history and dice roll results to keep track of the ongoing conversation and game progress.
* From the chat box component, I can scroll up to view previous chat logs from other players and dice roll results. 