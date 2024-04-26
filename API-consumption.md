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
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 26 points)</strong>
</summary>

<bloquote>
You can get a maximum of 26 points after completing this section. You can check more detailed assessment criteria in the Lovelace return box for Deadline 5. 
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

Client that enables an end user to interact with the API via a web interface. The goal is to make it easy for any user to do user and game management with a modern and familiar UI. The management functionality is anything that the APIs (Users + Game/auxiliary) provide, restricted only by the user's authorities. I will consider both APIs in the client section because even though the Game API is auxiliary in this context, in reality it's a major part of the whole system and took probably longer to implement than the users API.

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

![Screenshot 2024-04-26 at 19 55 05](https://github.com/jannetahkola/PWP/assets/19854947/f932ec79-12c4-491f-8f48-06fea6a35d39)

Use cases (Users API):

- Login (`/users-api/auth/login`)
- Logout (`/users-api/auth/logout`)
- List/add/modify users
  - GET `/users-api/users`
  - POST `/users-api/users`
  - PUT `/users-api/users/{id}`
- List/modify user-role associations
  - GET `/users-api/users/{user_id}/roles`
  - POST `/users-api/users/{user_id}/roles`
  - DELETE `/users-api/users/{user_id}/roles/{role_id}`
- List/modify role-privilege associations
  - GET `/users-api/roles/{role_id}/privileges`
  - POST `/users-api/roles/{role_id}/privileges`
  - DELETE `/users-api/roles/{role_id}/privileges/{privilege_id}`
- List roles
  - GET `/users-api/roles`
- List privileges
  - GET `/users-api/privileges`

Use cases (Game API):

- Connect to Game WebSocket API (STOMP)
  - GET or whatever it does internally to `/game-api/ws` using the ws protocol - SockJS/HTTP is disabled
- Read game process status
  - GET `/game-api/game/status`
- Start/stop game process
  - GET `/game-api/game/process`
  - POST `/game-api/game/process`
- Modify server icon
  - PUT `/game-api/game/files/icon`
  - Read and served by the game process itself via its proprietary API, so no GET 
- Read/modify server config
  - GET `/game-api/game/files/config`
  - PUT `/game-api/game/files/config`
- Download game executable
  - POST `/game-api/game/files/executable/download`
- Read game executable download status
  - GET `/game-api/game/files/executable/download`
- Read game executable metadata
  - GET `/game-api/game/files/executable/meta`
---


## Client design
### GUI layout

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Draw a diagram of the client layout. Students can use any software they want to do the sketching. For more professional-like design, students can use any wireframing tool available in Internet. Some of them can be found from <a href="https://www.hostinger.com/tutorials/best-wireframing-tools">https://www.hostinger.com/tutorials/best-wireframing-tools</a>. <a href="http://pencil.evolus.vn/Default.html">Pencil </a>is free, open source and easy to use. Other options are Visio and Balsamiq (you need a license). You can also create the UI using a paper and a pencil and scan the resulting drawing.
</bloquote>

</details>

---

![Screenshot 2024-04-26 at 20 23 54](https://github.com/jannetahkola/PWP/assets/19854947/0f354bae-7f89-4b63-a620-0d8d9f31a123)

![Screenshot 2024-04-26 at 20 25 09](https://github.com/jannetahkola/PWP/assets/19854947/ebb2b088-9277-410e-b3ef-3bd5a2857600)

![Screenshot 2024-04-26 at 21 01 21](https://github.com/jannetahkola/PWP/assets/19854947/d6c05d14-e0d9-4327-98ad-c6fdfd44d8f1)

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

![Screenshot 2024-04-26 at 21 03 47](https://github.com/jannetahkola/PWP/assets/19854947/00a7c8c3-94c4-4ee3-9345-cdb7741e6a07)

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

Users API:

![Screenshot 2024-04-26 at 20 30 59](https://github.com/jannetahkola/PWP/assets/19854947/df8dcd15-f38f-4283-a9d3-bea6bb2b9f1a)

![Screenshot 2024-04-26 at 20 31 21](https://github.com/jannetahkola/PWP/assets/19854947/6a68b2f0-784e-4e97-80fb-f26928974742)

![Screenshot 2024-04-26 at 20 38 59](https://github.com/jannetahkola/PWP/assets/19854947/14ac5dae-5bdf-4835-9757-70590fc4f6b0)

![Screenshot 2024-04-26 at 20 38 05](https://github.com/jannetahkola/PWP/assets/19854947/a4ba3398-4fa1-48ea-acd6-724b57608fa4)

Game API:

![Screenshot 2024-04-26 at 21 04 57](https://github.com/jannetahkola/PWP/assets/19854947/25880868-f32e-4ab9-8a36-6d55033a3af1)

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

As described before, the Game API provides endpoints for managing a Minecraft game executable. This includes downloading the executable onto the host, process lifecycle management (running/stopping the executable and listening for events), reading and writing its I/O for game logs and commands, and modifying its configuration and icon.

Process I/O will be read and listened to via additional threads for performance. Their lifecycle must be tied to the main process thread. Proper synchronisation is needed to avoid creating duplicate processes and other unexpected behaviour. Starting/stopping the process takes time so we need to fail or queue all requests to that operation until the previously started operation is complete. There also must be a way to poll the status of this operation for better UX.

To control user access to these functionalities, the Game API relies on the access token produced by the User API, as well as its roles/privileges endpoints. Because these can be updated at any point, we can't reliably include them in the access token. Instead, they need to fetched before a request with a valid access token is processed further.

With OAuth2, it's often an accepted trade-off that an old access token may stay valid for a short period of time after it has been refreshed. Here we don't have an OAuth2 compliant system, and the access token lives much longer without refresh functionality. Thus, any data that may change should be stored in it.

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

![Screenshot 2024-04-26 at 21 07 46](https://github.com/jannetahkola/PWP/assets/19854947/b143ea13-f392-4845-a9f7-eb370077b6fc)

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
| Everything | Janne Tahkola | ~60h | 
|||| 
|||| 
|||| 
|||| 