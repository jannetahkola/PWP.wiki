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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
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
| Users       | /users | Read or create users | GET, POST | x |
| User      | /users/{id} | Read or modify a user | GET, PUT | x |
| User roles      | /users/{id}/roles | Read or create user role associations | GET, POST | x |
| User role      | /users/{user_id}/roles/{role_id} | Read or delete a singular user role association | GET, DELETE | x |
| Current user      | /current-user | Same as GET /users/{id} but takes the user id from the bearer token | GET | x |
| Roles     | /roles || GET | x |
| Role     | /roles/{id} || GET | x |
| Role privileges     | /roles/{id}/privileges | Read or create role privilege associations | GET, POST | x |
| Role privilege     | /roles/{role_id}/privileges/{privilege_id} | Read or delete a singular role privilege association | GET, DELETE | x |
| Privileges     | /privileges || GET | x |
| Login       | /auth/login | | POST | x |
| Logout       | /auth/logout | | POST | x |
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
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

Unexpected changes in response format or content type.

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

Each resource (user, role, privilege) is identified by a unique identifier that is generated by the DBMS. Endpoints to read/modify these resources through this identifier are available when appropriate.

Links to relevant endpoints are returned with each response in HAL format. The expected format for modifying operations can be requested by providing HAL-FORMS content type in the Accept header. 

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

Spring provides converters for Java base types such as Integer, and [URI to entity conversion](https://docs.spring.io/spring-data/rest/docs/current/api/org/springframework/data/rest/core/UriToEntityConverter.html) is not used for simplicity's sake, so nothing extra is implemented on that front.

All responses however are converted into HATEOAS based resource representations that may contain links. Support for HAL+JSON and HAL-FORMS media types are enabled via the Spring HATEOAS library, which configures Spring to produce responses that adhere to these specifications, depending on the requested media type.

In practice, the method definitions for each endpoint declare some Java class as their return type. These classes extend the RepresentationModel class which comes with a `links` field and methods for managing them. Most of the time, each class representing a database entity has a corresponding representation model. This separation is done so that the differences between database and REST operations are easier to manage. 

Entity models are converted into representation models using "assemblers" that map the fields and augment the created response models with relevant links. Links are created by either 

- Using reflection-based utilities from Spring HATEOAS which produce links from given REST resource classes and their methods (i.e. the request handlers)
- Using the methods provided by RepresentationModel to create IANA-based self links, e.g. when adding a Location header after a POST request

### Problems

Both HAL and HAL-FORMS are quite restrictive in their spec and by extension so is Spring's support for them. HAL does not allow controls but instead requires using e.g. HAL-FORMS on top of it if you want to expose modifying operations and their templates via the response.

For example, the HAL-FORMS templates that Spring produces do not allow the target URLs to be templated URLs, meaning that it forces the API design to be pretty "granular". You can't have a template with a link targeting a singular resource, unless the template comes as part of that singular resource, where you know and are able to provide it the exact resource IDs. Things like `{id}` are removed from template target URLs.

I caved in to the spec and now return these DELETE links when the full URL is known. Due to this, the link list returned by `GET /user/{user_id}/roles` will include two links for each role:
- a link with the rel `self` that refers to the role as a user-role association (`users/{user_id}/roles/{role_id}`)
- a link with the rel `role` that refers to it as its own resource (`/roles/{role_id}`).

That's okay. Now take a look at the resulting response for a single user role:

```json
{
    "id": 3,
    "name": "ROLE_VIEWER",
    "description": "Access to view limited data",
    "privileges": [
        
    ],
    "_links": {
        "self": {
            "href": "http://localhost:52504/users-api/users/3/roles/3"
        },
        "role": {
            "href": "http://localhost:52504/users-api/roles/3"
        }
    },
    "_templates": {
        "default": {
            "method": "DELETE",
            "properties": [
                
            ]
        }
    }
}
```

Consider the `self` link representing the user-role association. The whole purpose of it was to be a link to DELETE the association. However, most of the time the `self` link is there for fetching that resource, but it may additionally accept other methods indicated by the templates section. In my opinion the API does not feel right unless there's also a corresponding GET endpoint.

We could also do it by making the `self` link point to the role as its own resource:

```json
{
    "id": 3,
    "name": "ROLE_VIEWER",
    "description": "Access to view limited data",
    "privileges": [
        
    ],
    "_links": {
        "self": {
            "href": "http://localhost:52567/users-api/roles/3"
        }
    },
    "_templates": {
        "default": {
            "method": "DELETE",
            "properties": [
                
            ],
            "target": "http://localhost:52567/users-api/users/3/roles/3"
        }
    }
}
```

But since we are now treating the resource as an association, it also does not feel right if the `self` link refers to the role as its own resource.

In the end I also implemented an additional `GET /user/{user_id}/roles/{role_id}` to represent the association separately. This GET is not really needed or used. From practicality point of view this is just unnecessary bloat on the API, but it did force it to become more semantically correct.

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

All schemas are declared as Java classes using [Jackson](https://www.baeldung.com/jackson-annotations) and [Java Bean API](https://www.baeldung.com/java-validation) annotations in conjunction with the [Hibernate Validator](https://www.baeldung.com/spring-boot-bean-validation). Jackson is used to define processing rules such as letter case or read-only fields, or whether to fail when encountering unknown fields. Java Bean API annotations tell the Hibernate validator how to validate objects and fields for e.g. missing or incorrect values.

Both are integrated into Spring Boot so that we can mostly survive by simply adding the desired annotations to the Java classes that represent a request or response schema. We can, for example, declare that an API should consume JSON only, and Spring will use a Jackson mapper that's preconfigured for JSON to deserialise the request body, and then validate the resulting Java object further with Hibernate Validator. Same goes for response serialisation, meaning the resulting JSON must be valid.

The schemas are fairly simple, consisting of mainly required, non-null or non-blank validations for string fields. The User schema contains a couple fields with more complex validations:

- `username`: required, not blank, must match a regex pattern and size constraints
  - Each user must be identifiable by a username that does not cause e.g. SQL injection risks
- `password`: required, not blank, must match size constraints
  - Each user must have a password that is not too short for security reasons. The only character restriction is that whitespaces are not allowed. SQL injection is not a concern because it's stored as a base 64 encoded hash
- `created_at`: not null, read only

The same schema is used for GET, POST and PUT methods, thus `password` is required only with POST requests and `created_at` is managed by the database.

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

Hibernate provides a L1 cache out of the box, which is enabled by default via [Spring's OSIV pattern](https://www.baeldung.com/spring-open-session-in-view). In practice this means that each queried entity within the same request is cached and reused. This applies to the Users API as a whole, and while this isn't a common use case, it's there nonetheless.

Because the Users API is called quite a lot by the auxiliary service, a more comprehensive cache such as Hibernate's L2 cache would be ideal. This has not been implemented yet. The problem is that for the first time ever, I chose to let Hibernate manage everything instead of writing the database schema manually. This means that associations are not handled on the DBMS level, which leads to some complications that I need to solve for the L2 cache to work properly.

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

A successful username/password authentication generates a JWT that should be included as a bearer token in all calls to restricted resources. Logout will revoke the token by storing the JWT ID. This storage is checked on each request for the ID of the given bearer token.

---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|||| 
|||| 
|||| 


