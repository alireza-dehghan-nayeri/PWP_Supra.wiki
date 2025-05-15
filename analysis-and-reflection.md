# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>

</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---
Name: Santosh Rokaya

Future work on the project can significantly enhance both functionality and maintainability. Currently, the client is a command-line tool; developing a GUI-based mobile application with support for Google Sign-In and deployment on a cloud platform like Google Firebase would greatly improve user experience and scalability. To reduce boilerplate, the hand-written converters for resources such as Food, Recipe, and Ingredient could be replaced with a generic converter utility or a schema library like Marshmallow. API documentation should be embedded directly in the code using OpenAPI-compatible tools such as connexion decorators or Flasgger to ensure consistency and ease of maintenance. Standardizing error responses across all endpoints using a unified JSON schema would improve client-side error handling. Additionally, implementing role-based access control (RBAC) would provide better security for multi-user interactions, and adding a lightweight analytics dashboard could deliver insights into user behavior. Finally, integrating continuous integration and deployment (CI/CD) pipelines would streamline development and enable automated testing and deployment.

---
Name: Alireza Dehghan Nayeri

One of the main areas I would focus on to improve our RESTful API is the overall architecture and code maintainability. Since I was new to web development at the beginning of this course, we initially implemented the API by closely following the instructions without fully exploring alternative methods. However, as I’ve gained more understanding, it’s clear that the way we structure our API has a significant impact on how scalable and maintainable it becomes.

To improve this, I would start by researching and comparing different architectural patterns, such as layered architecture, hexagonal architecture, or even a domain-driven design (DDD) approach. Each of these has different strengths depending on the nature of the project. For example, in our project, where domain logic might grow over time, DDD could help us separate business rules from infrastructure code, leading to better separation of concerns and easier testing.

Another critical improvement involves the hypermedia controls in our API. We currently use a MASON builder helper class to generate hypermedia responses. However, the way we handle these controls is fragmented, some logic lives in the model’s serialize function while other parts reside in the resource classes. This inconsistency could cause problems when changes are needed, especially if we want to reuse or refactor this logic.

To address this, I would refactor the API to centralize hypermedia control logic in one place, possibly in the helper or a dedicated builder layer. This would reduce duplication, make the controls easier to update, and allow for a clearer mapping between the business logic and the way it’s exposed through hypermedia.

---
Name: Fatemeh Soufian Khakestar

To further improve the RESTful API, I would address the error handling mechanism. Right now, the error handling logic is scattered across different resource classes, especially in collection and item resources that share similar methods. This not only leads to repeated code but also makes the system harder to maintain and extend.

A better approach would be to move the error handling into a dedicated, reusable error handler class. This class could standardize the way we return error responses—ensuring consistent formats, HTTP status codes, and messages across all endpoints. This improvement would also make it easier to manage different error types (e.g., validation errors, authentication failures, not found errors) in one central place. In the long term, it would help us deliver a more professional and predictable API interface for consumers.

Another improvement would be to implement asynchronous communication where appropriate, using tools like RabbitMQ. During the course, we were introduced to message queues, and I found the concept very useful—especially in scenarios where services need to communicate or perform background tasks. For example, if our API had to interact with a third-party service (e.g., for payment processing or notifications), using RabbitMQ would allow us to handle that communication asynchronously and reliably, improving both performance and fault tolerance.

Finally, I would apply the deployment techniques we learned—particularly Docker on virtual machines—to containerize and deploy the API. Doing so would improve the portability of our application, make environment setup easier, and ensure consistency between development and production environments. By combining this with continuous integration and delivery (CI/CD) practices, we could have a more efficient development lifecycle and faster feedback loops.

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---
Name: Santosh Rokaya

One of the key takeaways from this project was the inconsistency in our URL design. We mixed numeric IDs (e.g., /api/food/123) with readable names (e.g., /api/recipe/Pizza-Margherita), which made it difficult to remember which format to use for each endpoint. A more consistent approach using either numeric IDs or UUIDs across all routes would have improved clarity, while keeping human-readable names in the response bodies or front-end display. On a positive note, our decision to structure the API around core resource classes like Food, Ingredient, and Recipe without over-fragmenting the endpoints helped keep the API surface clean and manageable. In future projects, we plan to continue evaluating whether new resources are truly necessary, or whether query parameters can be used to extend existing ones. One area we regret not exploring was the development of a mobile application with Google Sign-In integration, which could have streamlined user onboarding and enabled features like subscription-based access. Additionally, we recognized the need for stronger team communication more regular meetings, collaborative discussions, and intermediate presentations would likely have improved alignment and overall project quality. This project reinforced the value of consistency in API design, thoughtful feature planning, and effective team collaboration.

---
Name: Alireza Dehghan Nayeri

If I were to start this project again after completing the course, the first thing I would approach differently is how we structured and divided tasks within the team. While we got off to a strong start and made noticeable progress early on, our lack of web development knowledge at the time led to several issues with time management and task distribution. We often underestimated the complexity of certain parts of the system, which caused delays and required significant rework.

Now that I have a much clearer understanding of the development process, I would prioritize planning tasks in a logical sequence—starting with core components like data models, then gradually layering on routes, business logic, and finally, features like hypermedia. This structured approach would allow us to avoid jumping into complex solutions too early and help allocate our time more efficiently.

One specific decision I would reconsider is the creation of a generic resource mixin class for handling database operations across resources. Our initial idea was to abstract out shared logic for functions like get_all and get_by_id, which would allow centralized error handling and reusable patterns. However, building this abstraction too early turned out to be problematic. Because the class was generic, making changes for specific cases—especially during the hypermedia implementation—became very complex. We ended up revising the logic several times and eventually chose to remove the mixin class altogether.

If I were to restart the project now, I would delay building such abstractions until the core logic was stable. This would prevent us from premature generalization and reduce time lost in debugging and restructuring.

---
Name: Fatemeh Soufian Khakestar

If I had the chance to restart this project after completing the course, the first major change I would make is to our approach to writing tests. Initially, due to limited understanding, we wrote tests that were tightly coupled with specific implementations. This caused a lot of issues later in the project—especially when we refactored code or added new features like hypermedia support. We found ourselves constantly updating or rewriting existing tests to reflect changes in the internal logic.

Instead, I would now focus on writing decoupled, behavior-driven tests, where the emphasis is on the expected outcomes rather than internal workings. This would involve testing public interfaces and business logic in isolation and using smaller unit tests to cover individual branches and edge cases. For example, instead of writing one large test for a PUT method in a resource, I would break it into multiple smaller tests, each verifying specific conditions like validation, successful updates, and failure scenarios.

Another area I would approach very differently is documentation and onboarding. As the codebase grew and features were added, our README and setup instructions quickly became outdated. This made it frustrating to resume work after a break, as even simple tasks required retracing old steps. If starting over, I would make it a habit to continuously update the README and include clear setup instructions, environment details, and examples for using the API. This not only improves developer efficiency but also makes collaboration smoother.

Lastly, I would improve our use of version control and project management tools. Throughout the project, we often created branches and started coding immediately without first discussing task priorities or tracking progress. This led to frequent merge conflicts and duplicated efforts. If we had used GitHub issues properly—logging tasks, assigning responsibilities, and prioritizing work—we could have avoided these inefficiencies. A structured workflow using issues and pull requests would help align the team, reduce conflicts, and enable us to track progress more transparently.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---
Name: Santosh Rokaya

This project highlighted several key technical and architectural challenges. The use of custom URL converters for resources like Food, Recipe, and Category allowed flexible routing but introduced significant complexity. Maintaining these converters added overhead and increased the learning curve, suggesting that a simpler and more consistent approach such as using numeric IDs or UUIDs would have improved maintainability.

Working with SQLAlchemy's many-to-many relationships, especially between Recipe and Ingredient, also proved challenging. It required a solid grasp of SQLAlchemy's relationship mechanics and thoughtful model design, particularly when it came to serialization for API responses.

Our implementation of Mason hypermedia controls was an ambitious choice. While it offered powerful tools for building RESTful interactions, embedding link-relations and control objects correctly across endpoints involved a lot of trial and error. This sometimes led to mismatches between the API's behavior and client-side expectations.

We also encountered inconsistencies in error handling - some endpoints returned JSON errors; others plain text - especially between the core API and the auxiliary service. This underlined the need for a clearly defined and unified error-handling strategy from the beginning.

Overall, the experience reinforced the value of keeping APIs consistent, architectures simple, and technical standards aligned early in the development process.

---
Name: Alireza Dehghan Nayeri

As I mentioned in the previous section, the main difficulties I encountered were largely due to my limited knowledge at the beginning of the course. The early part of the project, especially the initial development of API endpoints and basic resource classes, was the easiest for me. At that stage, I could closely follow the step-by-step instructions provided in the exercises, which gave me a clear path to follow and didn't require deep architectural decisions.

However, the most difficult part for me was definitely time management and task division. Even though the course spanned several months, I underestimated how much time would be needed—not just to learn the material, but to fully understand and apply it. As we progressed and the tasks became more complex, it became harder to balance learning with implementation. If I had more experience at the start, I believe I could have planned my workload more realistically and contributed more efficiently to the team effort.

Another significant challenge was the hypermedia implementation, particularly the designing of the control map diagram. Understanding the concept of hypermedia, especially through the provided material in Lovelace, was very difficult for me. While the explanation focused heavily on an example project (MusicMeta), it didn’t directly translate to our project, which made it harder to apply. I had to spend a great deal of time re-reading the documentation and trying to understand how the concept of hypermedia controls could apply to our unique set of resources. Creating a coherent diagram that connected all the endpoints with proper controls was a long and mentally demanding task.

---
Name: Fatemeh Soufian Khakestar

For me, one of the most challenging aspects of the project was writing and maintaining the test cases. At first, test writing seemed straightforward. However, as the project evolved—especially after integrating hypermedia features—we had to revisit and revise many of the existing tests. Since we had written over 100 test cases, the process of updating them became time-consuming and repetitive. In hindsight, we should have abstracted or reused error-related test logic for similar resources, as many of the error scenarios were nearly identical. This would have saved time and made the test suite easier to maintain.

The easiest part of the project, in contrast, was working with the initial data models and simple resource methods like GET and POST. These followed a consistent structure and were well-explained in the exercises, which made it easy to implement them without confusion. At that stage, we could progress quickly because we were not yet dealing with more advanced features like hypermedia or asynchronous messaging.

Despite the difficulties, I found the project to be an excellent learning experience. One reason for this was the strict assessment criteria outlined in Lovelace. These criteria were very specific, and while it was challenging to meet them, it pushed us to continuously revise and refine our implementation. Even when the revisions were frustrating, they led to deeper learning and a stronger understanding of RESTful design principles.

Overall, while certain parts of the project were more demanding than expected, the experience of working through those challenges has significantly improved my skills and confidence in web development.


---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---
Name: Santosh Rokaya

The course was an excellent and highly practical learning experience that deepened my understanding of RESTful APIs, hypermedia controls, and secure client-server communication. I particularly appreciated the hands-on exercises involving real-world scenarios like MusicMeta, Sensorhub, and file synchronization, which reinforced complex concepts such as schema-driven design, idempotency, and asynchronous messaging using RabbitMQ. The use of TLS authentication, certificate-based verification, and dynamic hypermedia clients taught me how to build secure, robust, and adaptable systems in a scalable way. The thoughtful progression from basic request handling to implementing generic client classes, file synchronization logic, and publish/subscribe patterns with RabbitMQ provided a strong architectural perspective on modern API-driven applications. Moreover, integrating schema-based user prompts and automation within clients offered insight into how flexible systems can be built to evolve with changing APIs. While some advanced tasks could benefit from additional troubleshooting guidance or visual diagrams, the course overall provided strong technical grounding, enhanced problem-solving skills, and valuable, industry-relevant capabilities that we can confidently apply in full-stack development, system integration, and real-world software engineering projects.

---
Name: Alireza Dehghan Nayeri

Firstly, I want to emphasize that this course was one of the most valuable and insightful learning experiences I’ve had so far. The depth of knowledge I gained was far greater than in any previous course. The combination of theoretical explanation and hands-on project work made the learning feel both practical and relevant.

That said, there are a few areas where the course could be improved. One of the biggest challenges we faced was during the deployment exercises, particularly due to limited access to the VM resources. We had to wait in queues, which slowed our progress. Additionally, the need to manually contact course staff to request keys created communication issues within our team. In one instance, a team member had already contacted the course staff without informing the rest of us, which led to confusion and delay. I believe this could be improved by automating the provisioning of access keys through Lovelace, so that each team can independently retrieve what they need without relying on staff availability.

Another area for improvement is the extra exercises. While they are a great idea in theory, the volume of additional work felt overwhelming. I found it discouraging to even begin them, as it felt like a significant time commitment. If the scope of extra exercises was more manageable, I would have been more motivated to complete them, especially if they were broken down into smaller, optional mini-tasks.

---
Name: Fatemeh Soufian Khakestar

I also found this course incredibly rewarding. It provided practical, real-world skills that I had not encountered in previous coursework, especially in relation to REST principles, Docker deployment, and integration patterns like RabbitMQ. One of the aspects I truly appreciated was how specific and detailed the assessment criteria in Lovelace were. While meeting all of them was sometimes tough, they pushed us to refine our implementation and understand the "why" behind every design decision. I strongly believe this part of the course should not be changed.

However, I think the learning materials could be made more accessible. The sample code shown in Lovelace exercises was useful, but often reused across different contexts. It would be far more effective to have a well-documented GitHub repository with the same examples, organized in branches or folders corresponding to different exercises. This structure would allow students to browse, clone, and experiment with the code more easily, enhancing the self-paced learning experience.

Another improvement I would suggest is the addition of content related to streaming data and modern AI use cases, such as integrating LLMs or building chatbot functionality. These topics are becoming increasingly relevant in industry, and having even a brief introduction on how they relate to web service architecture would give students a forward-looking perspective.

Finally, setting up the development environment for deployment was a bit more manual than expected. Detailed guidance on configuring IDEs (like VS Code) for SSH development, including debugging and file syncing directly on VMs, would have been extremely helpful. Including a setup guide or even a video tutorial on this topic could save students a lot of time and frustration.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 
|||| 
