
# Important information for Deadline 5


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 5** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section your group must design, implement and test a client application that uses the RESTful API implemented by you. If you utilize HTML and JavaScript, it is mandatory that the HTML is contained in static files. It means that your server cannot generate HTML dynamically (using PHP or JSP).  All modifications made to the webpage must be done in the client side using javascript. Of course,  you can use anchors (<a>) to load a new URL. Please, consider  the <a href="http://en.wikipedia.org/wiki/Same_origin_policy">Same Origin Policy"</a>  because it might cause problems to your client implementation. It is recommend to host the files in a local HTTP server and not directly in your file system. We will give you more instructions in Exercise 4. 

In addition, you must include an auxiliary service that interacts with your API (and possibly the client). 

</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Learn how to use APIs</li>
<li>Implement a client that uses the project API</li>
<li>Implement an auxiliary service that interacts with your API</li>
</ul>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 30 points)</strong>
</summary>

<bloquote>
You can get a maximum of 30 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
</bloquote>

</details>

---

# RESTful Client


## Client application description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the application. You must clarify which are the goals of the application and why a user would like to use this application. <strong>You must also state what is the functionality provided by the RESTful API used by this application.</strong>


</bloquote>

</details>

---
The client application implemented consumes and uses resources defined/integrated for the whole food manager in order to give user a convenience to perform CRUD operations. Client application uses the urls returned by the resources in order to perform further operations for a user where a user can add, update, view and delete Food, Recipes, Nutritional Info, Categories and Ingredients. User will be shown an interactive terminal app where the user will be given options to deal with each resource after the input of right key that client demands for. Client application is directly interacting with APIs and database in order to achieve the end goal. 

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a use case diagram of your application. For each case, specify which is the API resource/s that cover the given functionality

</bloquote>

</details>

---
![UML](https://github.com/user-attachments/assets/aadf32eb-718c-40b3-9290-e43a648da98a)



---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools">http://webdesignledger.com/tools/13-super-useful-ui-wireframe-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

<img width="217" alt="Screenshot 2025-05-14 at 20 43 04" src="https://github.com/user-attachments/assets/fd3dec4c-24e1-4d3e-a8de-bfaffd5b769d" />
<img width="675" alt="Screenshot 2025-05-14 at 20 43 16" src="https://github.com/user-attachments/assets/854915f6-33f4-483b-ab2b-a3befdf25aa1" />
<img width="508" alt="Screenshot 2025-05-14 at 20 43 31" src="https://github.com/user-attachments/assets/280a41ab-3ede-484b-8624-972a55471b1d" />


---

### Screen workflow

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw the screen workflow of your client (which are the possible screens that you can access from one specific screen?)

</bloquote>

</details>

---
This is the Category Menu Workflow and it stays the same for all other resources throughout the whole project
<img width="478" alt="Screenshot 2025-05-14 at 21 55 26" src="https://github.com/user-attachments/assets/f4671037-49e2-4601-bbdb-44f2ed295305" />

## Client implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the client application.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the application (if it exists).</li>
	<li>We recommend to include a set of scripts to run your application and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the client</li>
			<li>How to configure and run the client</li>
			<li>How to run the different tests of your client (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> addition, should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Implement your client and include a few screenshots of the final version of the client to show that meets the requirements*

---


# Auxiliary Service

## Service description
### Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
You must provide a description of the service. You must clarify which are the goals of the service and how it interacts with your API (and possibly the client). The service can be autonomous entity that does some automated work on the API (data cleaning, calculating composites etc.), or it can be commanded from the client interface to perform heavier tasks that would clog the API server itself (statistics generation, recommendation algorithms etc.). 

</bloquote>

</details>

---

Auxiliary Service Overview
--------------------------

The Auxiliary Service is a lightweight, standalone layer designed to augment and streamline interactions with your core Supra Main API. Rather than having clients directly hit the main API for every request—or embedding caching, analytics or AI logic into that service—it cleanly separates these concerns into its own process boundary. Here’s what it does and why it matters:

---

Caching for Performance & Resilience
------------------------------------

What it caches:

- The complete “Foods” collection  
- The complete “Nutrition-Info” collection  

How:  
On startup and then at a configurable interval (default: every 10 minutes), the service issues HTTP requests (with an `Accept: application/vnd.mason+json` header) to the Supra Main API’s endpoints, storing the full payloads in memory.

Why:

- Reduces load on the main API (fewer repeated calls).  
- Improves response times for clients by serving from memory.  
- Graceful degradation if the main API is temporarily unreachable (clients still see the last-known cache).

---

Consumption Logging & Aggregate Stats
-------------------------------------

- Endpoint: `POST /api/consume` – clients record that “2 Apples” (or any other food item) were consumed.  
- In-memory store: The service holds a list of consumption events (timestamped item + quantity).  
- Stats endpoint: `GET /api/stats` computes simple aggregates (e.g. total units consumed per item) on the fly, without touching the main API.

---

AI-Powered Summary
------------------

- Endpoint: `GET /api/summary`  
- What it does: Collates the current cached Foods, Nutrition-Info, and recent consumption stats into a structured prompt, then calls out to a Mistral AI inference host.  
- Result: Returns a concise, human-readable natural-language summary (e.g.  
  > “Today you logged 5 Apples and 3 Bananas; overall you have 20 food items in your catalog—5 low-calorie, 10 moderate, 5 high-calorie…”).  
- Why: Enables clients to get high-level insights without building AI logic into their own apps or overloading the main API with prompt orchestration.

---

Health Check
------------

- Endpoint: `GET /api/health` simply returns:
  ```json
  { "status": "up" }

All core URLs (Supra API endpoints, Mistral host), port number, and cache interval are controlled via environment variables—making it easy to deploy in different environments or point at mock services for testing.

The service is just a single Python script (service.py) with Flask and APScheduler, so it can be run via python service.py, flask run, or under any WSGI server (e.g. Gunicorn).

In summary, the Auxiliary Service acts as a performant, resilient facade in front of the API—offloading caching, recording usage, and generating AI summaries. Clients benefit from faster responses and richer insights, while the main API remains focused strictly on core CRUD operations.

---

### Functional requirements

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Provide a diagram that shows how the service communicates with other parts in the ecosystem.

</bloquote>

</details>

---

<img width="226" alt="Image" src="https://github.com/user-attachments/assets/91a2a062-64e2-4c0d-95ef-eeed14297a1b" />

---
## Auxiliary service implementation

<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the auxiliary service.&nbsp;</li>
	<li>External libraries. You can also report them in the <a href="doc/README.md">README.md</a> if the libraries are very big or need to be installed.</li>
	<li>The code for testing the service (if it exists).</li>
	<li>We recommend to include a set of scripts to run your service and tests (if they exist).</li>
	<li>A <a href="doc/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup/install the service</li>
			<li>How to configure and run the service</li>
			<li>How to run the different tests of your service (if you have implemented unit testing)</li>
		</ul>
	</li>
</ol>
<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). Check Exercise 4 for examples on how to document the code.
<strong> Should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources.</strong>
</bloquote>

</details>

---

:pencil2: *Do not need to write anything here. Implement your service*

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 