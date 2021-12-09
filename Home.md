# Game Finder (Generic placeholder name only, feel free to add ideas for a real app name)

Authors:
1. Matt Watkins (matthewwatkins@csu.fullerton.edu)
2. Jasmine Nguyen (msjas@csu.fullerton.edu)
3. Dyanna Ramirez (dramirez2426@csu.fullerton.edu)
4. Michael Nguyen (MikeKietNguyen@csu.fullerton.edu)

## Overview
### Summary
We are making an app allowing users select their favorite games or game genres, and get recommendations based on that.

### Platforms
It will run on Android devices.

## Background and motivation
We were all collectively interested in video games and wanted to build and app in that direction. It ended up with a game search/ recommend app where users can look up recommendations and explore different genres of video games they might like.

## Features
Here is the jamboard for the visual wireframe mockups: https://jamboard.google.com/d/1cZRX5eWVQEQOcMuAPpyqhIOtjMNWf8otAMJh7fzsaHU/edit?usp=sharing

1. Game Browser Page [Matt] - The game browser page will pull a list of games and display them neatly for the user to select and view more details.
2. Search Bar Page [Jasmine Nguyen] - This will list out the different types of genres that games belong to. There will be a search bar to easily access it.
3. Login/Options Page [Dyanna Ramirez] - This provides the user with an interface that lets them login and change user settings to their choosing. A logged in user account also allowed to have saved favorites.
4. Favorites Page [Michael Nguyen]- Will allow users to add games to their favorites page where they can keep track of the games they like or want to get.

## Progress
### Check-in 1
#### Matt Watkins:
Created basic layout of the app with a nav bar

#### Todo list:
1. Work on homepage layout

#### Jasmine Nguyen:
Created an XML that utilizes SearchView and ListView. 

#### Todo list:
1. I want to figure out how to create a class that binds to the XML file.

#### Michael Nguyen
None as of yet.

#### Todo list:
1. Create a basic favorites page and connect it to the navigation bar.

#### Dyanna Ramirez:
None as of yet 

#### Todo list:
1. create a basic login page for the user.

### Check-in 2:
#### Matt Watkins:
-Wrote some API code

-Converted activity to fragment

#### Todo list:
-Navigation code to connect with bottom bar

-Game Detail view page connected with game browser page

#### Jasmine Nguyen:
I reinstalled Android Studio and I have yet to fix the bugs to see the code.
I also created a list of genres for the searchview

#### Todo list:
Going to try to debug and eventually push the code onto the main branch.

#### Michael Nguyen
 - Created basic xml page for the favorites
#### Todo list
 - Waiting for game items in homepage to start implementing it
#### Dyanna Ramirez:
Created a basic login page for the user.


#### Todo list:
Going to try and connect it to the application and set up an options/settings page as well


### Check-in 3:
#### Matt Watkins:
- Added code for the game detail page as well as navigation code
#### Todo list:
- Fix the back button
- Use actual data instead of placeholder text

#### Jasmine Nguyen:
- Tried to implement RecyclerView onto the SearchBar page so it can list the all the inputted genres as the user searches

#### Todo list:
- Trying to fix bugs on why searchView has an error 
- Learning the new code on filtering and debugging to run smoothly


#### Michael Nguyen
 - Connecting the Favorites activity to the navigation bar

#### Todo list
 - finish connecting the favorites page to the nav bar
 - load up hard coded games into the favorites page
#### Dyanna Ramirez:
 - set up of basic options/settings screen
 - began setting up navigation for login (must debug)

#### Todo list:
 - learn what kind of settings we will be using specifically
 - learn to apply those settings and add FAQ and about sections
 - debug settings and navigation code

### Check-in 4:
#### Matt Watkins:
- Added game database code with room
- Fixed navigation issues with detail page
#### Todo list:
- Connect database code with views

#### Jasmine Nguyen:
- still figuring out how to debug recyclerview
- was able to debug the search view
- I think I made the page twice so will need to decide which view I want to stick with
#### Todo list:
- going to get a code working and integrate into member's code for next check


#### Michael Nguyen
- connected favorites to navigation bar in branch

#### Todo list
- debugging conflicts and issues when pulling into main

#### Dyanna Ramirez:
 - still figuring out navigation function
 - setting up registration page along with database

#### Todo list:
 - debug settings and navigation code
 - debug databse

### Check-in 5:
#### Matt Watkins:
- Wrote code to pull data from API with Retrofit and Moshi
- Integrated navigation code so the bottom bar works
#### Todo list:
- Display images instead of just text data
- Pass data to detail page

#### Jasmine Nguyen:
was able to utilize fragment onto the navigation bar
#### Todo list:
could not figure out how to search, so just added a edittext for now
need to figure out how to properly search


#### Michael Nguyen
- added options to the nav bar
- tried to create some unit tests for the navigation

#### Todo list
- finish up unit tests for the navigation
- merge navigation with everyone else's


#### Dyanna Ramirez:
 - updated databases for both registration and login
 - attempted some fixes for the navigation

#### Todo list:
 - finish editing options screen
 - debug
 - merge code with everyone else





*Design document template is based on [Chromium’s Design document template.](https://docs.google.com/document/d/14YBYKgk-uSfjfwpKFlp_omgUq5hwMVazy_M965s_1KA/edit)*

