[[ https://github.com/bounswe/bounswe2016group1/blob/master/images/Use_Case_Diagram.png ]]

**USE CASE #1**

**Name:** Search

**Actors:** Registered and unregistered users, food servers.

**Description:** Search is an action in the program that every user can be able to perform to be able to find the restaurants 

and foods related to a keyword. The system will show the foods and restaurants that matches with the keyword considering 

also user's profile information. 

**Goal :** Finding restaurants and foods using a keyword.

**Preconditions:**

All users are able to perform search but only registered user can be able make search in accordance with their profile page info.

**Details:**

* User will enter keyword to be able to find the restaurant or foods and make search.

* If there are more than one context a word is used in the system the user will select one or more of them.(semantic search)

* The system will not show the results that are not suitable for the user by checking the profile information of the user.

* If a food is searched by more people, that food will be shown first.

* If user did not specify any information on the profile page, then the system will not check profile info and it will show all results.

* If a restaurant is preferred by more people, that restaurant will be shown in higher order.

* System will add the searched keywords to search history to offer the user the most recently searched keywords.

<br><br>

**USE CASE #2**

**Name:** Add Food

**Actors:** Food servers.

**Description:** Add Food is an action that allows food servers to add a new food to their restaurant profiles. The food 

servers will have to specify ingredients and the price for the food that is going to be added.



**Goal :** Adding the desired food to the restaurant profile of the food server.

**Preconditions:**

All food servers who created their restaurant profiles are able to use add food option

**Details:**

* Add food option will be available for food servers who created restaurant profiles.

* Food server will choose the add food option on his restaurant profile to put a certain kind of food to the menu.

* The system will ask for ingredients of the food to be entered.

* The existence of the ingredients food server entered will be checked in the ingredients database.

* If the ingredient food server entered is not in the ingredient database the system will inform the food server about the inexistence of that ingredient.

* Total calories, protein and fat percentage will be calculated using the ingredient database and will be provided to food server.

* The system will prompt food server to enter a price for the added food .
