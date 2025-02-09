# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

The food recipe Web API provides functionalities for users to manage foods and their recipes. Users can add new foods or create new recipes for existing foods, and all of them are publicly accessible. They can also delete or modify recipes and foods, but only those they have personally added.

Recipes can be searched by name or ingredients. They can also be sorted based on nutritional values, such as calories. Another functionality of this API allows users to filter food recipes based on categories (for example, gluten-free). Generally, users can access foods and their recipes through various sorting, filtering, and searching options.

This API could exist as part of a fitness meal planning and nutrition monitoring platform. Such a platform could use this service to set up meal planners and provide analytics of users’ nutrition and the nutritional value of their meals through a dashboard. In this service, the food recipe API is responsible for managing foods, their recipes, and the nutritional values of meals based on their ingredients.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

The API allows users to access foods and recipes, add new food recipes, and retrieve their ingredients and nutritional information. Also, if the user is authorized, they are allowed to update the preexisting recipe.

The system stores all available foods along with their recipes. The food is a general category or type of food, such as "Pasta," while the recipe is a specific way to prepare that food, like "Pasta Alfredo" or "Pasta Pesto". Each food entry includes a name, a list of recipes (as each food can have multiple recipes), a description, and an ID.

A recipe consists of multiple ingredients, along with associated nutritional information and category. Each ingredient has attributes such as name, image URL, and ID. Nutritional information includes attributes like ID, recipe ID, calories, fat, and protein.

The category includes a name and a description, with each category specifying a type of recipe, such as Quick & Easy or vegan.

A meal consists of one or more foods and a serving time (e.g., breakfast, lunch, or dinner). Meals can be part of a meal plan, with each meal plan specifying a duration and being associated with a specific user.

![image](https://github.com/user-attachments/assets/560b316a-155a-493d-82b0-08343915966d)


---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

A mobile application would serve as a client for the Food Recipe API, allowing users to input their available ingredients and specify a maximum cooking duration. Based on this input, they can retrieve a list of recipes that require only the given ingredients and fit within the specified cooking time.
Additionally, each user can contribute by adding new recipes that are accessible to all users. These recipes are labeled with the creator's name. This application helps users decide what to cook for a meal based on the ingredients they already have at home. It could be particularly useful for students and junior cooks.

Examples of services that this API could provide include a fitness meal planning platform for people and fitness enthusiasts who focus on health and plan their meals and diet. For instance, a fitness meal planner application would offer a comprehensive database of recipes and their nutritional information, tailored to users' dietary preferences and goals. This application would allow users to search for recipes based on ingredients or filter them by category, type, or nutritional information limitations, such as calorie limits.
By selecting a recipe, users can view its nutritional information, required ingredients, and step-by-step instructions for preparation.
Connecting recipes to user profiles would enable personalized meal planning based on individual fitness goals.
Additionally, users can monitor their total nutritional intake through a dashboard by logging the meals they consume and retrieving recipe data.

## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---

The Food Recipe Web API would be implemented as a CRUD RESTful API. A CRUD REST API is a widely adopted design pattern for building web services. This API provides a means to create, read, update, and delete recipes, ingredients, and nutritional information using HTTP methods (POST, GET, PUT, and DELETE). The API facilitates efficient storage, retrieval, modification, and deletion of recipe-related data. This type of API is essential for managing recipes, ingredients, and their nutritional details.

An example of an API offering similar functionality to ours is the [FatSecret Platform API](https://platform.fatsecret.com/docs/guides).

The [FatSecret Platform API](https://platform.fatsecret.com/docs/guides) is an interface that provides access to a comprehensive database of food, recipes, and nutritional information. It allows developers to search for food items and recipes and retrieve their nutritional data and ingredients. The main endpoints of the API include resources for managing food, recipes, and nutritional logs, which support operations such as creating, updating, deleting, and retrieving foods and recipes.

An example client that uses the FatSecret Platform API is the [FatSecret App](https://www.fatsecret.com/). This app's digital health solutions help people achieve their weight loss goals, find accurate nutrition information, and power global health apps. Through these, it positively impacts the weight and health journeys of millions of lives around the world.

In the Nutrition API section of the [main page](https://www.fatsecret.com/#fatsecret-platform) of this app, it is mentioned that the API used is FatSecret.

Based on the functionalities, this API can be considered a CRUD REST API. It supports Create, Read, Update, and Delete operations through standard HTTP methods (GET, POST, PUT, DELETE):

* [Food Categories: Get All](https://platform.fatsecret.com/docs/v2/food_categories.get): This is a utility method, returning the full list of all food categories. &rarr; **GET** `https://platform.fatsecret.com/rest/food-categories/v2`
* [Profile - Foods: Create](https://platform.fatsecret.com/docs/v2/food.create): Creates a food for the user according to the parameters specified. &rarr; **POST** `https://platform.fatsecret.com/rest/food/v2`
* [Profile - Saved Meals: Edit Meal By ID](https://platform.fatsecret.com/docs/v1/saved_meal.edit): Records a change to a user's saved meal. &rarr; **PUT** `https://platform.fatsecret.com/rest/saved-meals/v1`
* [Profile - Recipes: Delete Favorite](https://platform.fatsecret.com/docs/v1/recipe.delete_favorite): Deletes the specified recipe from the user's favorite. &rarr; **DELETE** `https://platform.fatsecret.com/rest/recipe/favorites/v1`

P.S. : Actually, in the following parts, the API documentation is unclear:

- The request parameters could be explained more clearly. While common parameters are listed, their descriptions are sparse. Including comprehensive explanations, expected data types, and example values for each parameter would help prevent potential misinterpretations.

- There is no sample request payload included. More detailed, real-world scenarios demonstrating the request and response cycles would be beneficial. This should include sample payloads for various endpoints and typical use cases.

- Additionally, there are no examples of error responses. The information provided on potential error responses is limited.
---
## AI Disclaimer

For the first deliverable of the PWP course, we mainly use AI for correcting texts and generating markdown text. We also get help from AI to find the related work.

---
## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Meeting|All|1.5h| 
|repo and wiki setup|Alireza|0.5h| 
|writing overview|Fatemeh|1h| 
|writing main concepts and relations|Ailyah|1h| 
|API Uses|Santosh|1h| 
|Related Work|Alireza|1h|