# Important information for Deadline 4
---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this chapter, the students&nbsp;<strong>must document their RESTful API. The minimum requirements are summarized in the&nbsp;<a href="">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. Note that if you do not meet Minimum Requirements this section wont be evaluated.</strong>

<h3>SECTION GOALS: </h3>
<ul>
<li>Understand connectedness and/or hypermedia</li>
<li>Write API documentation</li>
</ul>

<p>
	You have two options:
		<ol>
			<li>Implement the API using a non-hypermedia format (RESTful CRUD). In this case, it is mandatory that all your resources are connected. <strong>You cannot get full points in this section if you do not design your API using an hypermedia format</strong></li>
			<li>Using an hypermedia format. Lots of examples provided in Exercise 3. You can get full points. In this case you need to clearly include in the documentation a profile with link relations and semantic descriptors.</li>
		</ol>

</p>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 15 points)</strong>
</summary>

<bloquote>
You can get a maximum of 15 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API documentation

## Resource relations
---

:pencil2: *Diagram*

![diagram](https://github.com/shukhrat121995/gallery-api/blob/main/api_diagram.drawio.png)

The following is the list and explanations of the `api/category`, `api/category/<id_category>` resources:
* retrieve-all-category: all categories are retrieved
* retrieve-specific-category: category of interest is retrieved 
* authorized-category-create: authorized user can create the category.
* authorized-category-update: authorized user can update the category of interest.
* authorized-category-delete: authorized user can delete the category of interest.

The following is the list and explanations of the `/api/wallpaper/<wallpaper_id>/` resource:
* authorized-wallpaper-create: authorized user can create the wallpaper.
* authorized-wallpaper-update: authorized user can update the wallpaper of interest.
* authorized-wallpaper-delete: authorized user can delete the wallpaper of interest.
* wallpaper-retrieve: any user can get the wallpaper of interest.

The following is the list and explanations of the `/api/search` resource:
* create-search: user can create a search (e.g. `/api/search?format=api&limit=20&offset=0&query=&order=likes`)

The following is the list and explanations of the `/api/contact-us` resource:
* create-contact: new feedback is created

The following is the list and explanations of the `/api/user/create/` resource:
* create-user: a new user is created in DB

The following is the list and explanations of the `/api/user/token/` resource:
* create-token: a new token is created  associated with a new user in DB
* update-token: token can be updated
---

## API design

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<p>Use any of the tools presented in Exercise 3 to document the API. 

For all resources you must cover:
<ul>
<li>The possible HTTP methods exposed by this resource</li>
<li>The headers in the request and responses</li>
<li>The media type utilized (in the response Content-Type header). If you are utilizing your own media-type you must describe it in the section Own media type implementation.</li>
<li>If you are using an hypermedia type you must provide the profile utilized, including. 
<ul>
<li>Link relations. Include methods and format of the requests if they are defined in the media type. Use as much as possible IANA defined relations.</li>
<li>Semantic descriptors. If you utilize a descriptor used in some other profile (e.g. <a href="http://schema.org/docs/schemas.html">schema.org</a>) provide the link. </li>
<li>If you are extending other profiles, do not forget to link to the extended profile.</li></ul></li>
<li>The format of the HTTP response body, providing a clear example. If necessary, comment the example.</li>
<li>The format of the HTTP request body (just for PUT/POST), providing a clear example. If necessary, comment the example.</li>
<li>The error conditions, status code and format of the error response, providing a clear example.</li></ul>

</bloquote>

</details>

---


:pencil2: <strong>The link to the API documentation</strong>

https://documenter.getpostman.com/view/3012446/UVyn2JV6



---

## Hypermedia Implementation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if your API uses hypermedia</strong>
</summary>

<bloquote>
Declare your chosen mediatype, and provide your reasoning for choosing that mediatype. For each custom link relation defined in your API's namespace, explain why it was needed (i.e. why there wasn't a suitable relation in the IANA standard). Explain how Connectedness is achieved in your API.
</bloquote>
</details>

---

:pencil2: <strong>It is not ready!!!</strong>

The chosen mediatype is ???. It's used because it defines 

The custom link relations are defined so everything is explicit and there are unique relations. Even though edit and delete existing in the IANA standard, we defined our own custom links, so everything is clear by just looking at the name of the link relations.

The connectedness is achieved as all the resources are linked together. This means that from every resource, the client can move to other resources as they wish.


---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Hypermedia implementation|Shuhkrat Mirrakhimov|30h| 
|Fixing mistakes from the previous meeting|Shuhkrat Mirrakhimov|10h|
|Fixing mistakes from the previous meeting |Savidu Dias|15h| 
|Making of documentation|Savidu Dias|5h| 
|Making of documentation|Mariia Shushakova|10h| 
|Fixing unit-tests |Mariia Shushakova|10h|
