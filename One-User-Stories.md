# User Stories

## Users

### Sign Up

* As a user with no account, I want to be able to sign up for one
  * From the '/signup' page
    * I would like to be able to enter a username, password, and confirm my password
    * I would like to be logged in to a new level 1 character
      * Where I can see the map
  * If my passwords do not match or I used an already existing name
    * I would like to see the errors

### Log In
* As a user with an account but unauthorized, I want to be able to log in to my account.
  * From the '/login' page
    * I would like to enter my username and password
    * I would like to be logged into my account after entering my details correctly
       * Where I can see the map
  * If I put in my details incorrectly
    * I would like to see the errors

### Demo User
* As a visitor with no account I would like a button to allow me to log in to a demo character to see what the site is like.
  * When I'm on the '/login' page
    * I can click on Demo User and log in to a demonstration account without having to type anything in to the form.

### View User
* As a logged in user I can see my user
  * While on any part of the site
    * I can see my name, hp, max hp, experience, level, and ramen.
    * I can access the items page from here

### Log Out
* As a logged in user, I want to see a Log Out button on my character sheet.
  * While on any part of the site
    * I can click on the Log Out button, be logged out and redirected to the login page.

## Items

### Buy
* As a logged in user I can visit the '/items' page
  * Shown a list of items and prices
    * Buy option for any items I have enough ramen to purchase
      * New items bought are nameable and can be given descriptions
  * Shows a list of all items I have
    * Items are re-nameable and able to have their descriptions changed
  * Show my current items and counts

### Use
* As a logged in user on the '/items' page
  * Can click 'use' on an item to use it
    * The count decreases by 1 or the item disappears if the count is now zero

### Sell
* As a logged in user on the '/items' page
  * Can sell items back to the store for one fourth of what they cost
  * Decreases the count by 1 or the item disappears if the count is now zero

### Drop
* As a logged in user on the '/items' page
  * Can drop all of an item, deleting it from inventory

## Attacks

### Learn
* As a logged in user on the '/attacks' page
  * Can see a list of available attacks and what they cost
  * Can train an attack if I can afford it
    * The attack is added to attacks list with a user-provided name and description
  * Learned attacks show up as options in a fight

### Upgrade
* Can upgrade an attack if I can afford the higher cost

### Edit
* Can rename and/or change the description of a learned attack

### Remove
* Can forget an attack, deleting it from learned move list

## Fight

### Fight a Monster
* As a logged in user with an active fight taking place
  * While anywhere on the site
     * Redirected to '/fight'
  * While on '/fight'
    * Shown the monster and its current health
    * Given the option to attack using any available attack
  * After attack, show the turn result
    * If monster is defeated, show rewards
      * Then redirect back to the last location visited
    * If not defeated, update health bar and go another round

## Equipment
* As a logged in user I can view currently worn equipment
  * while on '/equipment'
    * I can see what is being worn
    * I can create new equipment from pre-requisite item resources
      * Equipment is named
    * I can upgrade equipment with further resources
    * I can take equipment off

## Map

### View Map
* As a logged in user I can view the map
  * While on '/map/<locationId>'
    * I can see the available locations
      * They can be clicked on to visit which takes me to their page
    * I can see the unavailable locations
      * They are greyed out but display their requirements to visit

## Encounter

### Choose an encounter
* As a logged in user I can see encounters at a location
  * While on '/location/'
    * Encounters display with their descriptions and are clickable
    * Fights start after encounters are clicked on if appropriate



