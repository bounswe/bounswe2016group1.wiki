# Glossary  
* **Application:** The system will be developed later by the team.
* **Users:** The people who will use the system.
    * **Regular Users:** The people who will use the system to search and share the food they eat. 
        * **Registered Regular Users:** Regular users who have created and logged in to their accounts.
        * **Unregistered Regular Users:** Regular users who are using the system without creating or logging in to their accounts.
    * **Restaurant Owners:** The people who will use the system to promote their restaurants to regular users.
* **Percentage:** Hundred times of the value of amount of the specified matter divided to other matters in the food.
* **Filtering:** The system which only shows the restaurants or foods which are related the specified word or property.
* **Vegan Option:** The option that prevents showing the foods which contains matters of animal origin.
* **Nutritient:** Matters which are contained by the specified food.
* **Serving Time:** Average time which is needed for the food to be prepared and serviced.
* **Food Comparison:** The feature which allows the user to show multiple foods' nutritients, calories, prices and service time. 
* **Comment:** Written posts which will be placed under foods' and restaurants' page by the users related to these.
* **Media:** Pictures and videos related to the food or restaurant.
* **Eating(Consumption) History:** The time sorted list of what the user has eaten before.
* **Profile:** Unique pages which show information about the user or the restaurant.
* **Favorites:** The list of selected restaurants and foods which are added by the user.
* **Social Media Integration:** Benefiting legally from the popular social media services(Facebook, Twitter, etc.) for multiple purposes(like sharing or tweeting).
* **Tagging System:** Assigning related words to the foods.(For example, sushi can be tagged as "Japanese" or "Seafood")
* **Best-voted:** The restaurant that is voted with a higher average rate than the others.
* **Language of restaurants:** Set of languages which can be spoken by the waiters of the restaurant. 

#**Requirements**

#1.Functional Requirements
***
**Food and Restaurant Information**
       
       1.1.1 All regular users shall be able to see the information about the contents of foods.

           1.1.1.1 All regular users shall be able to see the total amount of calories a food contains.

           1.1.1.2 All regular users shall be able to see the protein percentage of a food.

           1.1.1.3 All regular users shall be able to see the fat percentage of a food.

       1.1.2 All regular users shall be able to see the average serving time of a food. 
 
       1.1.3 All regular users shall be able to see the language of restaurants.

       1.1.4 All regular users shall be able to see the most selected foods of a restaurant.  

       1.1.5 All users shall be able to see the best-voted restaurants in the neighborhood. 
***
**Filtering System**

       1.2.1 The regular users shall be able to filter the searched content according to their preferences.

           1.2.1.1 When vegan option is selected, the filtering system shall eliminate the foods that contain meat.

           1.2.1.2 The filtering system shall eliminate the foods that contain nutrients the registered regular user is allergic to, according to the information provided in their profile.

           1.2.1.3 The filtering system shall eliminate the foods that has a price higher than a specified value.

           1.2.1.4 The filtering system shall eliminate the foods that has higher serving time than a specified value.

           1.2.1.5 The filtering system shall eliminate the foods of some kind(desert, soup etc.).
***
**Search System**

       1.3.1 All regular users shall be able to make restaurant search by a keyword.
   
       1.3.2 All regular users shall be able to make food search by a keyword.
 
       1.3.3 Search system shall apply a string-match with the name of the food when a food is searched.

       1.3.4 Search system shall apply a string-match with the name of the restaurant when a restaurant is searched.

       1.3.5 All regular users shall be able to search foods that have calories less than a given amount.

       1.3.6 All regular users shall be able to search foods that have price less than a given amount.

 ***
**Semantic search**
 
       1.4.1 All regular users shall get autocomplete suggestions related to their intent when searching.
     
       1.4.2 All regular users shall get autocomplete suggestions related to the contextual meaning of keywords they provide when searching.
       
 ***
**Comment System**

       1.5.1 Only registered regular users shall be able to comment about the foods they ate.
   
       1.5.2 Only registered regular users shall be able to share a media as comments.

       1.5.3 The restaruant owners shall be able to reply to the comments.

       1.5.4 The comment system shall prevent registered regular users who haven't eat from a restarurant and the unregistered users from commenting about that restarurant. 
***
**Recommendation Feature**

       1.6.1 The application shall suggest foods according to the eating history of a registered regular user.

       1.6.2 The application shall suggest foods according to the information(the foods user likes and dislikes) in a profile of a registered regular user.
***
**Sorting Feature**

       1.7.1 When a criterion is selected, the system shall sort the foods according to that property.

           1.7.1.1 When 'calorie' is selected the sorting sytem shall sort the foods according to the amount of calories they contain in ascending order.

           1.7.1.2 When 'rate' is selected the sorting system shall sort the foods according to the ratings of the foods in descending order. 

           1.7.1.3 When 'price' is selected the sorting system shall sort the foods according to the price of the foods in ascending order.
  
       1.7.2 When 'vote' is selected, the sorting system shall sort the restaurants according to the votes in descending order.
 
***
**Social Features**

       1.8.1 Unregistered regular users shall be able to create their own profiles.

       1.8.2 Registered regular users shall be able to see their consumption history from their profiles.

       1.8.3 Registered regular users shall be able to rate the foods they ate.

       1.8.4 Registered regular users shall be able to share the foods they eat on the social media.

       1.8.5 Registered regular users shall be able to to mark a food as 'I ate that'. 

       1.8.6 Registered regular users shall be able to mark foods as their favorites. 

       1.8.7 The restaurant owners shall be able to create profiles for their restaurants.
   
       1.8.8 The restaurant owners shall add a menu to the restaurant's page.
      
       1.8.9 The restaurant owners shall add new food/meal to the existing menu.

       1.8.10 All users can see the registered regular users' profile pages.

       1.8.11 Registered user shall be customize the GUI by changing the background color of the GUI.

***
**Data Analysis**

       1.9.1  The system shall analyze the user actions considering consumption and search history of the users.
    .
       1.9.2  Food servers shall be able to see the result of the analysis.
     
       1.9.3 Food servers shall be able to see how many user consumed each food in a day.

       1.9.4 Food servers shall be able to see how many times a food is searched in a day.
  
 ***
**Registration and Account Management**

      1.10.1 The registration system shall ask the name and surname of the user during registration.
      
      1.10.2 The registration system shall ask the password(twice) of the user during registration.

      1.10.3 The registration system shall ask the e-mail address of the user during registration.
         
      1.10.4 The registration system shall ask the user type (food server or consumer) during registration.
 
      1.10.5 Food servers shall be asked ingredients while adding a food to the system.

      1.10.6 Food servers shall be asked price of the food while adding a food to the system.

      1.10.7 Food servers shall be asked total calorie of the food while adding a food to the system.
 
      1.10.8 Food servers shall be asked protein and fat percentage of the food while adding a food to the system.

***
#2.Non-Functional Requirements

2.1. All users shall be able to to use the application in different languages.
 
     2.1.1 The system shall take the language preference from the user while registering to the system.

     2.1.2 If the user is unregistered, the system shall be in English by default.

2.2. The system shall have an android version.

      2.2.1 The system shall work in the latest version of android.
 
2.3. The system shall have a web version.

       2.3.1 The system shall work in the latest version of Google Chrome.

2.4. There will be a graphical user interface to the system.
 
     2.4.1 The graphical user interface shall be designed in user-friendly manner.

2.5. Design of the android version of the program should be the same as web version.

2.6 The system shall show information about the application for the new users.
    
     2.6.1 A simple description of the application shall be provided.

     2.6.2 The system shall show tips about the usage of the application to the new users.
   
       