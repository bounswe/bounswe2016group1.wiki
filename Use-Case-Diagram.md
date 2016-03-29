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