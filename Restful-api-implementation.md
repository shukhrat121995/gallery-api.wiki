<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---

# RESTful API implementation
## List of implemented resources
---

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented? |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|Resource Name 1| `/api/characters` | returns a list of characters (filters for searching)| GET | YES ✔️|
|Resource Name 2| `/api/search` |returns a list of wallpapers that you specified in the url parameter (more description below table*) | GET |YES ✔️|
|Resource Name 3| `/api/likes/<wallpaper_id>/increase` |incrementing likes number of a specific wallpaper | PUT|YES ✔️|
|Resource Name 4| `/api/likes/<wallpaper_id>/decrease` |decrementin likes number of a specific wallpaper | PUT|YES ✔️|
|Resource Name 5| `/api/increment-views/<wallpaper_id>` |incrementing the views number of a specific wallpaper| PUT|YES ✔️|
|Resource Name 6| `/api/contact-us>` |post feedback from users, the body must contain full_name, email, and messager| POST|YES ✔️|
|Resource Name 7| `/api/wallpaper` |creates a wallpaper| POST|NOT YET :x:|
|Resource Name 8| `/api/wallpaper/<wallpaper_id>` |deletes a specific wallpaper| DELETE |NOT YET :x:|
|Resource Name 9| `/api/auth`  |  creates a token for a user, body must contain username and password| POST|NOT YET :x:|

*Resource Name2: `/api/search?format=api&limit=20&offset=0&query=&order=li`
- limit - number of objects in returned JSON, 
- offset - staring index, 
- query - can you be used in order to search for some specific wallpaper (e.g. "star wars", "yoda" and etc.), but if it is None it will select all available wallpapers inside your database, 
- order - you can set the order by likes, views, and date;
---

## Basic implementation
<details>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp; ✔️</li>
	<li>We recommend to include a set of scripts to setup and run your server ✔️</li>
	<li>A database file or the necessary files and scripts to automatically populate your database ✔️</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries) ✔️</li>
			<li>How to setup the framework ✔️</li>
			<li>How to populate and setup the database ✔️</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API ✔️</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application ✔️</li>
		</ul>
        <li>The external libraries that you have used ✔️</li>
	</li>
</ol>
</bloquote>

</details>

---

### RESTful API testing
<details>

<ol>
	<li>The code to test your RESTful API (Functional test) ✔️ </li>
	<li>The external libraries that you have used ✔️</li> 
        external libraries are listed in README.md file
	<li>We recommend to include a set of scripts to execute your tests. ✔️</li> 
instruction to execute tests in README.md file
	<li>A <a href="documents/README.md">README.md</a> file containing: ✔️
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>

[Test Framework](https://github.com/shukhrat121995/gallery-api/tree/main/tests-gallery-api)

Our test framework is written on Java. To run test see [README file](https://github.com/shukhrat121995/gallery-api/tree/main/tests-gallery-api#readme)
![run tests](https://github.com/shukhrat121995/gallery-api/blob/main/tests-gallery-api/readme.png) 

### The main errors that you detected thanks to the functional testing:
1. Some methods were incorrectly defined instead of PUT, it was used GET (e.g. `/api/increment-views/<wallpaper_id>`)
2. If update incorrect wallpaper_id, we got 500 instead of 404
```ruby
GET: "/api/increment-views/incorrect_id"

HTTP/1.1 500 Internal Server Error

<html lang="en">
  <head>
    <title>Server Error (500)</title>
  </head>
  <body>
    <h1>Server Error (500)</h1>
    <p/>
  </body>
</html>

java.lang.AssertionError: 1 expectation failed.
Expected status code <404> but was <500>. 
```

</details>

---

## REST conformance
### Addressability
The main purpose of the Star Wars art gallery is to provide end-users with a service that allows them to view the artwork. Additionally, we want users to be able to find artwork based on their favorite characters. Given the vast collection of artwork, the API should also facilitate functions for searching and filtering the collection. These information are exposed through resources as follows:

* `/api/characters/` provides a list of characters that can be later used to filter the artwork.
* `/api/search/` is a GET method that allows users to search through the collection, providing arguments through query parameters.

### Uniform Interface
The set of resources provides information to the client (web browser) in JSON format. This allows the client (developed using ReactJS) to retrieve this information in JSON format and present it in an elegant and meaningful way to the end-user.

### Statelessness
The purpose of this application is to present website visitors with the artwork. At its core, the application simply delivers media content in the form of images. As a result, none of the implemented rest APIs require mechanisms to keep track of the state of its clients.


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

:pencil2: *Write your text here*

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


