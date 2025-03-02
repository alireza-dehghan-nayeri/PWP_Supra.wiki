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

# RESTful API implementation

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

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|FoodListResource      |/api/foods/ |All food objects address|GET, POST|YES|
|FoodResource          |/api/foods/<food:food_id>/|A single food object address|GET, PUT, DELETE|YES|
|IngredientListResource      |/api/ingredients/ |All ingredient objects address|GET, POST|YES|
|IngredientResource          |/api/ingredients/<ingredient:ingredient_id>/|A single ingredient object address|GET, PUT, DELETE|YES|
|CategoryListResource      |/api/categories/ |All categories objects address|GET, POST|YES|
|CategoryResource          |/api/categories/<category:category_id>/|A single category object address|GET, PUT, DELETE|YES|
|NutritionalInfoListResource      |/api/nutritional-info/ |All nutritional-info objects address|GET, POST|YES|
|NutritionalInfoResource          |/api/nutritional-info/<nutritional_info:nutritional_info_id>/|A single nutritional-info object address|GET, PUT, DELETE|YES|
|RecipeListResource          |/api/recipes/|All recipe objects address|GET, POST|YES|
|RecipeResource      |/api/recipes/<recipe:recipe_id>/ |A single recipe object address|GET, PUT, DELETE|YES|
|RecipeIngredientResource          |/api/recipes/<recipe:recipe_id>/ingredients/|Address for managing ingredients within a specific recipe|GET, POST, PUT, DELETE|YES|
|RecipeCategoryResource|/api/recipes/<recipe:recipe_id>/categories/ |Address for managing categories associated with a specific recipe|GET, POST, PUT, DELETE|YES|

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
<table style="width:100%; table-layout:fixed; border-collapse: collapse;">
    <tr>
        <th style="width: 10%;">Converter</th>
        <th style="width: 8%;">File</th>
        <th style="width: 18%;">Used In URL</th>
        <th style="width: 12%;">Converts To</th>
        <th style="width: 8%;">Returns</th>
        <th style="width: 44%;">Reason for Choice</th>
    </tr>
    <tr>
        <td><b>CategoryConverter</b></td>
        <td><code>category.py</code></td>
        <td><code>/api/categories/&lt;category:category_id&gt;/</code></td>
        <td>Converts category ID <b>to int</b></td>
        <td><code>category_id</code></td>
        <td style="word-wrap: break-word;">Ensures category ID is always valid and prevents incorrect data from reaching the logic.</td>
    </tr>
    <tr>
        <td><b>FoodConverter</b></td>
        <td><code>food.py</code></td>
        <td><code>/api/foods/&lt;food:food_id&gt;/</code></td>
        <td>Converts food ID <b>to int</b></td>
        <td><code>food_id</code></td>
        <td style="word-wrap: break-word;">Ensures valid food ID and prevents errors in food-related operations.</td>
    </tr>
    <tr>
        <td><b>IngredientConverter</b></td>
        <td><code>ingredient.py</code></td>
        <td><code>/api/ingredients/&lt;ingredient:ingredient_id&gt;/</code></td>
        <td>Converts ingredient ID <b>to int</b></td>
        <td><code>ingredient_id</code></td>
        <td style="word-wrap: break-word;">Standardizes ingredient ID validation and ensures API receives only valid IDs.</td>
    </tr>
    <tr>
        <td><b>NutritionalInfoConverter</b></td>
        <td><code>nutritional_info.py</code></td>
        <td><code>/api/nutritional-info/&lt;nutritional_info:nutritional_info_id&gt;/</code></td>
        <td>Converts nutritional info ID <b>to int</b></td>
        <td><code>nutritional_info_id</code></td>
        <td style="word-wrap: break-word;">Prevents invalid nutritional info IDs from reaching the database.</td>
    </tr>
    <tr>
        <td><b>RecipeConverter</b></td>
        <td><code>recipe.py</code></td>
        <td><code>/api/recipes/&lt;recipe:recipe_id&gt;/</code></td>
        <td>Converts recipe ID <b>to int</b></td>
        <td><code>recipe_id</code></td>
        <td style="word-wrap: break-word;">Ensures recipe ID is always an integer and prevents incorrect URL parameters.</td>
    </tr>
    <tr>
        <td><b>Recipe (IngredientConverter)</b></td>
        <td><code>recipe.py</code></td>
        <td><code>/api/recipes/&lt;recipe:recipe_id&gt;/ingredients/&lt;ingredient:ingredient_id&gt;/</code></td>
        <td>Fetches <b>Ingredient object</b></td>
        <td><code>Ingredient</code></td>
        <td style="word-wrap: break-word;">Retrieves the full <b>Ingredient object</b> before processing to avoid redundant queries.</td>
    </tr>
    <tr>
        <td><b>Recipe (CategoryConverter)</b></td>
        <td><code>recipe.py</code></td>
        <td><code>/api/recipes/&lt;recipe:recipe_id&gt;/category/&lt;category:category_id&gt;/</code></td>
        <td>Fetches <b>Category object</b></td>
        <td><code>Category</code></td>
        <td style="word-wrap: break-word;">Ensures that recipes are assigned to valid categories before processing.</td>
    </tr>
</table>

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

:pencil2: *Write your text here*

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

:pencil2: *Write your text here*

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

:pencil2: *Write your text here*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 


