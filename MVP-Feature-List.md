Hamlet of Odium is a [browser-based](https://en.wikipedia.org/wiki/Browser_game) [role-playing game](https://en.wikipedia.org/wiki/Role-playing_video_game) very loosely based on Kingdom of Loathing.

## 1. Account creation, log in/log out, demo logins.
* Users can POST create a new account at character level 1, log in, and log out.
* Users can POST log in through a demo account.
* Logged in users can see their information and statistics. (GET)
* Logged in users can change their username if it is available. (PUT)
* The rest of the site is not visible without logging in.
* Redirected to the main map upon successful login.
* Logged out users are sent back to the login page.
* Logged in users can delete their account. (DELETE)

## 2. Items
* Logged in users can GET to see a list of items they have.
* Logged in users can POST purchase available items they do not have.
* Logged in users can PUT to purchase more of an item they already have.
* Logged in users can PUT to change the name of items in their inventories and/or write a description for items in their inventores.
* Logged in users can PUT to sell a number of items up to the total amount that they have.
* Logged in users can DELETE to drop all of an item that they have.

## 3. Attacks
* Logged in users can GET to see a list of attacks they have.
* Logged in users can POST to give a name to and learn a new attack with the required level and ramen.
* Logged in users can PUT an update to level up an existing attack with a higher level and more ramen.
* Logged in users can PUT an update to level up an existing attack with a higher level and more ramen.
* Logged in users can DELETE to forget an attack.

## 4. Fights
* Logged in users GET a fight with a monster from at an encounter they have chosen.
* Logged in users can POST an attack to a monster which attacks them back, and displays the results of a turn of combat.
* Logged in users can DELETE a monster if their next attack would defeat it, which gives them experience and money in the form of ramen.

## 5. Equipped items
* Logged in users can GET what equipment they are wearing.
* Logged in users can CREATE an equipment for a slot that doesn't have one.
* Logged in users can PUT improve equipment that is being worn.
* Logged in users can DELETE equipment to take it off.

## 6. Map
* Logged in users GET to see a variety of locations they can or cannot visit.
* Logged in users have available locations that are clickable to navigate into.
* Logged in users can see unavailable locations which are grayed out and show what character level they're available to visit.

## 7. Locations
* Logged in users GET are shown the encounters available at a location on the map they have visited.
* Logged in users POST (with payment amount) to choose which encounter to start from those available.
  * Logged in users see a page explaining the results of the encounter or are taken to a fight, if applicable.





