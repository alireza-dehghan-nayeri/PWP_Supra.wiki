# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. </strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 20 points)</strong>
</summary>

<bloquote>
You can get a maximum of 20 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

## RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---
:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description| Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|FoodListResource |/api/foods/ |Resource for handling operations on the list of food items|GET, POST|YES|
|FoodResource |/api/foods/<food:food_id>/|Resource for handling operations on a single food item|GET, PUT, DELETE|YES|
|IngredientListResource |/api/ingredients/ |Resource for handling list operations on ingredients|GET, POST|YES|
|IngredientResource |/api/ingredients/<ingredient:ingredient_id>/|Resource for handling operations on a single ingredient|GET, PUT, DELETE|YES|
|CategoryListResource |/api/categories/ |Resource for handling operations on the list of categories|GET, POST|YES|
|CategoryResource |/api/categories/<category:category_id>/|Resource for handling operations on a single category|GET, PUT, DELETE|YES|
|NutritionalInfoListResource |/api/nutritional-info/ |Resource for handling operations on the list of nutritional information items|GET, POST|YES|
|NutritionalInfoResource |/api/nutritional-info/<nutritional_info:nutritional_info_id>/|Resource for handling operations on a single nutritional information item|GET, PUT, DELETE|YES|
|RecipeListResource |/api/recipes/|Resource for handling operations on the list of recipes|GET, POST|YES|
|RecipeResource |/api/recipes/<recipe:recipe_id>/ |Resource for handling operations on a single recipe identified by its recipe_id|GET, PUT, DELETE|YES|
|RecipeIngredientResource |/api/recipes/<recipe:recipe_id>/ingredients/|Resource for managing ingredients associated with a specific recipe|GET, POST, DELETE|YES|
|RecipeCategoryResource|/api/recipes/<recipe:recipe_id>/categories/ |Resource for managing categories associated with a specific recipe|GET, POST, DELETE|YES|

---

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *We have wrote test cases for each api and encountered few issues that are given below: 
* Testing helped us in providing the valid required data schema to trigger the API
* Testing helped us in refining the error responses with appropriate status code
* Through testing we also figured out that the appropriate pytest fixtures are required to evaluate the API e.g triggering a GET request to utl "/api/recipes/1/ingredients/" should have recipe object fixture setup in order to pass the test case

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in these three principles: <strong>Addressability, Uniform interface, Statelessness</strong>. Provide examples (e.g. how does each HTTP method work in your API). Note that Connectedness will be addressed in more depth in Deadline 4.
</bloquote>

</details>

---

:pencil2: **Addressability**: Resources in API have unique URLs that point to their addresses. URL converters are used for convenience of converting the id in the URL and get object to ensure proper addressing of resources.
For example:

* /api/foods/ addresses the collection of all food items
* /api/foods/<food:food_id>/ addresses a specific food item
* /api/recipes/<recipe:recipe_id>/ingredients/ addresses ingredients within a specific recipe

Our API allows access to both whole collections and individual objects. For example:
* /api/recipes/ returns all recipes
* /api/recipes/1/ would return only the recipe with ID 1 
* /api/recipes/1/ingredients/ would return ingredients specifically for recipe 1.

:pencil2: **Uniform Interface**: Our API uses standard HTTP methods across all resources:
* GET: Used to retrieve resources without modifying them
* * Example: GET /api/categories/ returns all categories as JSON:
* * * [{"category_id": 1, "description": "Traditional Italian cuisine", "name": "Italian"}, {"category_id": 2, "description": "Meat-free dishes", "name": "Vegetarian"}

* POST: Used to create new resources
* * Example: POST /api/ingredients/ with a JSON body:
* * * ingredient = {
        "name": "Test Ingredient",
        "image_url": "test_ingredient.jpg"
    }
    Creates a new ingredient and returns the serialized resource.

* PUT: Used to update existing resources
* * Example: PUT /api/recipes/1/ with a JSON body:
* * * recipe = {
        "food_id": 1,
        "instruction": (
            "1. Make dough with flour, water, and yeast\n"
            "2. Spread tomato sauce\n"
            "3. Add fresh mozzarella and basil\n"
            "4. Bake at 450°F for 15 minutes"
        ),
        "prep_time": 30,
        "cook_time": 15,
        "servings": 4
    }
    Updates the specified recipe's attributes.

* DELETE: Used to remove resources
* * Example: DELETE /api/foods/1/ removes the food item with ID 1.

All resource operations follow a structure & pattern, making the API predictable to use.



**Statelessness**: API is stateless as it doesn't store information between requests. Each request contains all the information needed to process it:

* The cache implementation (@cache.cached) doesn't violate statelessness as it's simply an optimization technique.
* Each request to API processes independently.

<small>For example, when adding an ingredient to a specific recipe, data must have the <code>recipe_id</code> in the URL (<code>/api/recipes/&lt;recipe:recipe_id&gt;/ingredients/</code>) and the ingredient details in the request body. The server doesn't remember previous requests or maintain data between requests.</small>

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each.
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---
In our API, we rely on URL converters to handle path parameters efficiently. They validate parameters like IDs to ensure they are in the correct format before hitting the application logic, which helps eliminate unnecessary validation in route handlers. 

Using URL converters offers several benefits. First, they improve readability by centralizing validation logic instead of manually checking IDs in every endpoint. They also provide automatic validation, filtering out invalid parameters before they reach the main API logic. Additionally, some converters fetch database objects directly, ensuring valid references before further processing.

However, there are some trade-offs to consider. Fetching full objects in converters, such as `Recipe (IngredientConverter)`, adds extra database queries, which may slow down high-traffic endpoints. Debugging can also become more complex since conversions occur before the request reaches the route function, requiring developers to check both the converter and the route logic. Furthermore, converters are not suitable for free-text parameters like search queries, as they are better suited for structured data like IDs.

URL parameter handling follows a structured approach. IDs such as `recipe_id`, `category_id`, and `food_id` use converters to ensure they are valid integers. Some converters, like `Recipe (IngredientConverter)`, fetch full objects to verify their existence before processing. Free-text parameters, such as `search_query`, do not use converters since they don't require validation at the routing level.

### URL Converters Used in the API

| **Converter**                        | **File**               | **Used In URL**                                                   | **Converts To**                        | **Returns** | **Reason for Choice** |
|--------------------------------------|-----------------------|------------------------------------------------------------------|-----------------------------------------|-------------|------------------------|
| **CategoryConverter**                 | `category.py`         | `/api/categories/<category:category_id>/`                        | Converts category ID **to int**        | `category_id` | Ensures valid category ID |
| **FoodConverter**                     | `food.py`             | `/api/foods/<food:food_id>/`                                     | Converts food ID **to int**            | `food_id` | Prevents invalid food IDs |
| **IngredientConverter**                | `ingredient.py`       | `/api/ingredients/<ingredient:ingredient_id>/`                   | Converts ingredient ID **to int**      | `ingredient_id` | Standardizes ingredient ID validation |
| **NutritionalInfoConverter**           | `nutritional_info.py` | `/api/nutritional-info/<nutritional_info:nutritional_info_id>/`  | Converts nutritional info ID **to int** | `nutritional_info_id` | Prevents invalid nutritional info IDs |
| **RecipeConverter**                    | `recipe.py`           | `/api/recipes/<recipe:recipe_id>/`                               | Converts recipe ID **to int**          | `recipe_id` | Ensures valid recipe ID |
| **Recipe (IngredientConverter)**       | `recipe.py`           | `/api/recipes/<recipe:recipe_id>/ingredients/<ingredient:ingredient_id>/` | Fetches **Ingredient object** | `Ingredient` | Ensures ingredient exists before use |
| **Recipe (CategoryConverter)**         | `recipe.py`           | `/api/recipes/<recipe:recipe_id>/category/<category:category_id>/` | Fetches **Category object** | `Category` | Ensures recipe has a valid category |

---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

## JSON Schema Description and Validation Decisions

The JSON schemas for the **Food Manager** application define structured data representations for food items, recipes, ingredients, categories, and nutritional information. These schemas ensure data integrity, enforce relationships between entities, and apply necessary validation rules to maintain consistency.

## Key Validation Decisions

### **Primary Keys & Foreign Keys**
- Each entity has a unique `id` field as a **primary key** (`food_id`, `recipe_id`, etc.).
- Foreign key relationships are used to maintain referential integrity (e.g., `recipe_id` in `NutritionalInfo` ensures each recipe has only one nutrition entry).
- **Cascade delete** is applied to ensure that deleting a parent entity removes associated records (e.g., deleting a `Food` removes its `Recipes`).

### **Field Constraints**
- **String fields** (e.g., `name`, `description`) have length constraints:
  - `name` **max 64 characters**
  - `description` **max 255 characters**
  - Optimized for database performance.
- **Numeric fields** (e.g., `prep_time`, `cook_time`, `calories`) have `CheckConstraint` validations:
  - **Non-negative values** for `calories`, `protein`, `carbs`, and `fat`.
  - **Positive values** for `servings` and `quantity` in `RecipeIngredient` to prevent meaningless values.

### **Uniqueness & Required Fields**
- `name` fields in `Food`, `Ingredient`, and `Category` are **unique** to avoid duplicates.
- Fields essential to functionality (`instruction`, `prep_time`, `cook_time`, `servings`) are **required** (`nullable=False`).

### **Many-to-Many Relationships**
- `RecipeIngredient` and `RecipeCategory` are **association tables** linking `Recipes` to `Ingredients` and `Categories`, respectively.
- **Composite primary keys** (`recipe_id`, `ingredient_id` and `recipe_id`, `category_id`) ensure uniqueness in these tables.

### **Default Values**
- `unit` in `RecipeIngredient` defaults to `"piece"` to prevent missing measurement units.

These validations collectively ensure **data accuracy, enforce meaningful constraints, and maintain consistency** in the application.


---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---
### **Class‑Level Caching**  
We use a **class-level decorator** (`@class_cache`) to wrap all **GET methods** in our resources. This decorator:  
- **Caches the response** using the **full request path** as the key, meaning different URL parameters (like query strings) result in distinct cached responses.  
- **Sets a cache timeout** of **86400 seconds (24 hours)**.  
  - We chose **24 hours** because our data (**categories, food items, ingredients, nutritional info, recipes**) does **not change frequently**.  
  - This long duration **reduces repeated database calls** and **improves performance**.  

### **Manual Cache Clearing**  
For **data-modifying operations** (`POST`, `PUT`, `DELETE`), we use an **`auto_clear_cache` decorator** (or targeted manual clearing in some cases, as seen in the **Ingredient API**).  
- When a **modifying operation occurs**, the cache is **cleared immediately** to ensure that subsequent **GET requests** return fresh data.  

### 🛠️ Specific Endpoints:

### **Category API**  
#### **GET Methods**  
- **`CategoryListResource.get`** – Caches the **complete list of categories**.  
  - Since category data **rarely changes**, caching for **24 hours** minimizes database load.  
- **`CategoryResource.get`** – Caches the **details of a specific category** (by its **ID**).  
  - This ensures repeated requests for the **same category** are served quickly.  

#### **Cache Clearing**  
- **Any `POST`, `PUT`, or `DELETE` operation** in the category endpoints **automatically clears the entire cache** to prevent serving stale data.  

---

### **Food API**  
#### **GET Methods**  
- **`FoodListResource.get`** – Caches the **full list of food items**, reducing the database load for repeated requests.  
- **`FoodResource.get`** – Caches **details of an individual food item** by its **ID**.  

#### **Cache Clearing**  
- **Modifying operations** (`POST`, `PUT`, `DELETE`) in the **Food API** trigger a **cache clear**, ensuring that **any updates to food items** are immediately reflected in subsequent **GET responses**.  

---

### **Ingredient API**  
#### **GET Methods**  
- **`IngredientListResource.get`** – Caches the **full list of ingredients**.  
- **`IngredientResource.get`** – Caches the **details of a specific ingredient**.  

#### **Manual Cache Clearing**  
- In addition to **automatic cache clearing** provided by the **class-level decorator**, the **Ingredient API** includes a **custom `clear_cache` method** that:  
  - Uses **`cache.delete_memoized`** to **target and clear caches** for both:  
    - The **ingredient list**  
    - **Individual ingredients**  
  - **Targeted invalidation** helps maintain consistency **without clearing unrelated cached data**.  

---

### **Nutritional Information API**  
#### **GET Methods**  
- **`NutritionalInfoListResource.get`** – Caches the **list of nutritional information objects**.  
- **`NutritionalInfoResource.get`** – Caches the **details of a specific nutritional information item**.  

#### **Cache Clearing**  
- As with other resources, any **modifying operations** (`POST`, `PUT`, `DELETE`) trigger a **cache clear** to prevent serving stale nutritional data.  

---

### **Recipe API**  
#### **GET Methods**  
- **`RecipeListResource.get`** – Caches the **complete list of recipes**.  
- **`RecipeResource.get`** – Caches the **details of a specific recipe** by its **ID**.  
- **`RecipeIngredientResource.get` & `RecipeCategoryResource.get`**  
  - Both endpoints **cache recipe details** (including ingredients or categories).  
  - Even though these endpoints focus on **specific associations**, they use the **full recipe data caching strategy** to keep things consistent.  

#### **Cache Clearing**  
- **Modifying operations** (e.g., **adding/removing ingredients or categories, updating recipes**) automatically **clear the cache**.  
  - This ensures that **any updates** to **recipes or their associations** are reflected in subsequent **GET requests**.  

--- 
By implementing **class-level caching** and **manual cache clearing**, we:  
* **Reduce database load** and **improve performance** by caching frequently accessed data.  
* **Ensure data consistency** by automatically clearing outdated cache entries when updates occur.  
* **Use targeted cache clearing** (e.g., in the **Ingredient API**) to maintain accuracy **without affecting unrelated resources**.  
---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

Currently, our API **does not use authentication**, meaning **all endpoints are publicly accessible**.

The app is designed as a backend service intended to be consumed by external clients or front-end applications, which may handle authentication separately. This separation of concerns promotes modularity and allows flexibility in integrating with various identity providers.

While authentication is not currently implemented, the project structure supports easy integration of security mechanisms in the future (e.g., via Flask-Login, Flask-JWT-Extended, or OAuth extensions). 

---

## 📌 AI Disclaimer
For the third deliverable of the PWP course, we have mainly used AI for correcting texts and generating markdown text (readme and wiki). 

Additionally, we have used some reference from: [PWP_CrustyCrabs GitHub repository](https://github.com/khacha329/PWP_CrustyCrabs) to enhance our code quality and structure.  

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Food & Category API Resource |Alireza Dehghan Nayeri|2.5h| 
|Converters for Food & Category |Alireza Dehghan Nayeri|1.5h| 
|Ingredient API Resource |Fatemeh Soufian Khkestar|2h| 
|Nutrition Info API Resource |Fatemeh Soufian Khkestar|1h| 
|Converters for Ingredient & Nutrition Info |Fatemeh Soufian Khkestar|1h| 
|Recipe API Resource |Ailyah Christopher|2.5h| 
|API Tests for Recipe |Ailyah Christopher|1.5h| 
|Utils for Recipe API |Ailyah Christopher|0.5h| 
|Wiki Documentation for Recipe |Ailyah Christopher|0.5h| 
|API Caching |Santosh Rokaya|2h| 
|Wiki Documentation |Santosh Rokaya|0.5h| 
|PyLinting |Santosh Rokaya|1h| 
|Code Structuring |Santosh Rokaya|1h| 
