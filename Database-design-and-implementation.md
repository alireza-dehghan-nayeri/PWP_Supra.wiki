# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---
### **_Food Table_**

Represents different types of food items that serve as the base category for recipes. Each food entry represents a general food type, under which multiple recipes can be created.

Each entry in this table contains an ID, a name, a short description, and an optional image. The ID is the primary key of this table and, therefore, it won't accept any null or duplicate values. The name represents the unique name of the food item. The description provides additional details about the food, such as its characteristics and region of origin. The image URL allows storing a picture related to the food, which can be used in recipe displays.

This table is related to the Recipe Table through a one-to-many relationship. One food item can have multiple recipes, but each recipe belongs to only one food item.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|food_id|integer|>= 0|the unique identifier for each food item|unique, not null|Primary Key| 
|name|string(64)|-|the name of the food item|unique, not null|-| 
|description|string(255)|-|additional details about the food item|nullable|-| 
|image_url|string(255)|-|link to an image of the food item|nullable|-| 

### **_Recipe Table_**

Represents recipes, each containing detailed instructions on how to prepare a specific dish. Each recipe belongs to a specific food item and may include multiple ingredients, categories, and nutritional information.

Each recipe includes an id, food_id, instruction, preparation time, cooking time, and servings. The food_id field links the recipe to a specific food item.

Additionally, each recipe has a many-to-many relationship with ingredients (through the `recipe_ingredient` junction table) and a many-to-many relationship with categories (through the `recipe_category` junction table).

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|recipe_id|integer|>= 0|the unique identifier for each recipe|unique, not null|Primary Key| 
|food_id|integer|>= 0|the food item to which the recipe belongs|not null|Foreign Key (food.id)| 
|instruction|text|-|the step-by-step guide to preparing the recipe|not null|-| 
|prep_time|integer|>= 0|the time required for preparation (in minutes)|not null|-|
|cook_time|integer|>= 0|the time required for cooking (in minutes)|not null|-| 
|servings|integer|> 0|the number of servings the recipe yields|not null|-|  

### **_Ingredient Table_**

Represents all individual ingredients that can be used in different recipes. Each ingredient has a unique name and an optional image URL to provide a visual reference.

The ingredient table is connected to the recipe table through the `recipe_ingredient` junction table, forming a many-to-many relationship. This allows each recipe to include multiple ingredients while ensuring that ingredients are organized efficiently. This table helps maintain a standardized set of ingredients, preventing duplicate or inconsistent names in recipes.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|ingredient_id|integer|>= 0|the unique identifier for each ingredient|unique, not null|Primary Key| 
|name|string(64)|-|the name of the ingredient|unique, not null|-| 
|image_url|string(255)|-|link to an image of the ingredient|nullable|-| 

### **_Category Table_**

Represents different tags and classifications for recipes. Categories help organize recipes based on characteristics such as meal type, dietary preference, or cooking method. For instance, a recipe can belong to categories like "Breakfast," "Vegetarian," or "Quick & Easy."

Each category has a unique name that indicates the type of classification, along with an optional description that provides additional details about the category's purpose.

Recipes are linked to categories through the `recipe_category` junction table, forming a many-to-many relationship. This means that one category can include many recipes, and, on the other hand, one recipe can belong to multiple categories.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|category_id|integer|>= 0|the unique identifier for each category|unique, not null|Primary Key| 
|name|string(64)|-|the name of the category|unique, not null|-| 
|description|string(255)|-|additional details about the category|nullable|-| 

### **_Nutritional Info Table_**

Represents the nutritional values of a recipe, including calories, protein, carbohydrates, and fat content. Each recipe has one nutritional record that shows its nutritional details, creating a one-to-one relationship. This means each nutritional record is linked to only one recipe and can't be shared with others.

This table helps users understand the dietary value of a recipe, allowing them to make informed food choices.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|nutritional_info_id|integer|>= 0|the unique identifier for each nutritional record|unique, not null|Primary Key| 
|recipe_id|integer|>= 0|the recipe to which the nutritional information belongs|unique, not null|Foreign Key (recipe.id)| 
|calories|integer|>= 0|the total calorie content of the recipe|not null|-| 
|protein|float|>= 0|the total protein content in grams|not null|-| 
|carbs|float|>= 0|the total carbohydrate content in grams|not null|-| 
|fat|float|>= 0|the total fat content in grams|not null|-| 


Totally, there are two junction tables to handle many-to-many relationships in the database:  

1. **recipe_ingredient** junction table: Handles the relationship between recipes and ingredients. Additionally, this table stores the quantity of each ingredient required for a specific recipe, along with its measurement unit.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|recipe_id|integer|>= 0|the recipe that uses the ingredient|not null|Primary Key, Foreign Key (recipe.id)| 
|ingredient_id|integer|>= 0|the ingredient used in the recipe|not null|Primary Key, Foreign Key (ingredient.id)| 
|quantity|float|> 0|the amount of the ingredient required for the recipe|not null|-| 
|unit|string(64)|-|the measurement unit of the ingredient|nullable, default = "piece"|-| 

2. **recipe_category** junction table: Handles the relationship between recipes and categories.

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|recipe_id|integer|>= 0|the recipe assigned to a category|not null|Primary Key, Foreign Key (recipe.id)| 
|category_id|integer|>= 0|the category to which the recipe belongs|not null|Primary Key, Foreign Key (category.id)| 

:pencil2: *Do not forget to include a diagram presenting the relations*

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 