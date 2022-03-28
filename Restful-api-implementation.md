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
|Resource 1: "category"| `/api/category` | returns a list of categories (filters for content)| GET | YES ✔️|
|Resource 2: "category"| `/api/category/<category_id>` | returns a particular category | GET | YES ✔️|
|Resource 3: "category"| `/api/category` | create the category | POST | YES ✔️|
|Resource 4: "category"| `/api/category/<category_id>` | update the category | PUT | YES ✔️|
|Resource 5: "category"| `/api/category/<category_id>` | delete the category | DELETE | YES ✔️|
|Resource 6: "search"| `/api/search` | returns a list of wallpapers that you specified in the URL parameter (more description below table*) | GET |YES ✔️|
|Resource 7: "wallpaper"| `/api/wallpaper/<wallpaper_id>` | returns an existing wallpaper JSON object | GET |YES ✔️|
|Resource 8: "wallpaper"| `/api/wallpaper/` | creates a new wallpaper | POST |YES ✔️|
|Resource 9: "wallpaper"| `/api/wallpaper/<wallpaper_id>` |updates an existing wallpaper | PUT |YES ✔️|
|Resource 10: "wallpaper"| `/api/wallpaper/<wallpaper_id>` |deletes an existing wallpaper | DELETE |YES ✔️|
|Resource 11: "wallpaper"| `/api/wallpaper/<wallpaper_id>/` |incrementing or decrement likes number or increments the views number of a specific wallpaper | PATCH|YES ✔️|
|Resource 12: "contact-us"| `/api/contact-us` |create a feedback from users, the body must contain full_name, email, and messager| POST|YES ✔️|
|Resource 13: "user"| `/api/user/create/` |registers a new user in the system| POST|YES ✔️|
|Resource 14: "token"| `/api/user/token/` |returns a token for an existing user| POST |YES ✔️|
|Resource 15: "user"| `/api/user/me/` |returns an existing ujer JSON object| GET |YES ✔️|
|Resource 16: "user"| `/api/user/me/` |updates an existing user credentials| PATCH |YES ✔️|

*Resource Name2: `/api/search?format=api&limit=20&offset=0&query=&order=likes`
- limit - number of objects in returned JSON, 
- offset - staring index, 
- query - can you be used in order to search for some specific wallpaper (e.g. "star wars", "yoda" and etc.), but if it is None it will select all available wallpapers inside your database, 
- order - you can set the order by likes, views, and date;

API documentation [link](https://documenter.getpostman.com/view/3012446/UVyn2JV6#3742abf8-ed61-4519-8d5f-91f4ea7a1799)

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
	<li>A README.md file containing: ✔️
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>

[Test Framework](https://github.com/shukhrat121995/gallery-api/tree/main/tests-gallery-api)

Our test framework is written on Java. To run test see [README file](https://github.com/shukhrat121995/gallery-api/tree/main/tests-gallery-api)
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
This principle states that everything of interest needs to be addressable with a uniform resource identifier, URI. When a client needs something from your API, it will send a request to the URI that belongs to the thing it needs, and it will always get the same resource as the response. One key thing to remember in REST: addresses are only assigned to resources, and they are essentially nouns. 

The main purpose of the Star Wars art gallery is to provide end-users with a service that allows them to view the artwork. Additionally, we want users to be able to find artwork based on their favorite characters. Given the vast collection of artwork, the API should also facilitate functions for searching and filtering the collection. In other words, the URI is always the target of an action.
Our URIs are designed as a tree structure that follows the data's inherent hierarchy. For instance, search method, settings (limit, offset, query, order) is underneath the search that produced them:
`/api/search?format=api&limit=20&offset=0&query=&order=li`

### Uniform Interface
This principle states that actions are based on HTTP methods, and their implementation must follow the HTTP standard. The HTTP methods that are commonly used in REST APIs are: GET, PUT, POST, and DELETE. In addition, PATCH is also used but unlike the other four, it lacks a clear standard, and thus its implementation will always be API specific.

In our implementation:
**GET** fetches a document from the API. This document will be the resource description of whatever is pointed at by the URI e.g `/api/search?format=api&limit=20&offset=0&query=&order=li`

**PUT** replaces a resource with a new one, i.e. it quite literally puts a resource into the addressed URI. It is used mostly for modify operations, even though it technically also enables the creation of new resources. e.g. `/api/likes/<wallpaper_id>/increase`

**POST** is not as standardized in the HTTP specification itself, but in the context of REST, it creates a new child resource that belongs to the addressed resource. e.g. `/api/wallpaper`

**DELETE** literally deletes the addressed resource.
e.g. `/api/wallpaper/<wallpaper_id>`

**PATCH** applies some kind of modification to the addressed resource. 

### Statelessness
The purpose of this application is to present website visitors with the artwork. At its core, the application simply delivers media content in the form of images. As a result, none of the implemented rest APIs require mechanisms to keep track of the state of its clients.


---

## Extras

### Schema Validation
Some Schema validation has been done in the frame of functional testing (look [verifyCharactersSchemaTest()](https://github.com/shukhrat121995/gallery-api/blob/main/tests-gallery-api/src/test/java/com/starwars/api/tests/GetCharactersTests.java) )

Also, some schemas are presented below for api-s: 
- `/api/category/`
- `/api/search/`
<details>

### JSON Schema:

```ruby
{
  "openapi": "3.0.3",
  "info": {
    "title": "Star Wars Arts",
    "version": "1.0.0"
  },
  "paths": {
    "/api/category/": {
      "get": {
        "responses": {
          "200": {
            "description": "provides the list of categories",
            "content": {
              "application/json": {
                "example": [
                  {
                    "id": 33,
                    "title": "darth vader",
                    "description": "Not only is Darth Vader the most iconic character in Star Wars, but in all of cinema history. The voice, the suit, the breathing, you instantly know it's Vader whether you are a Star Wars fan or not. A character as iconic as the movies themselves. <br>\\r\\nThe tragic story of his fall to the dark side is an absolute tragedy, but at the same time, we can relate to him for his turn. The reveal that he was Luke’s father is also one of the most iconic and heartbreaking scenes in cinema.",
                    "rank": 1
                  },
                  {
                    "id": 34,
                    "title": "obi-wan kenobi",
                    "description": "By any measure, Obi-Wan Kenobi was the greatest Jedi of his age. No other Jedi accomplished as much, sacrificed more, and above all, stayed true to his Order, Democracy, and the Republic. He even killed his own \\\"brother\\\" when it became the right thing to do. In the end, he even gave his own life to make sure Luke could get away, thus saving the galaxy again, with his last breath. No other Jedi delivered as many results as Obi-Wan.",
                    "rank": 2
                  }
                ]
              }
            }
          }
        }
      }
    },
    "/api/search/": {
      "get": {
        "responses": {
          "200": {
            "description": "provides results after image search",
            "content": {
              "application/json": {
                "schema": {
                  "$ref": "#/components/schemas/Image"
                },
                "example": [
                  {
                    "id": 818,
                    "collection": "luke skywalker",
                    "description": "Luke and Grogu in bamboo by ElfenEar",
                    "image": "http://localhost:8000/media/images/luke%20skywalker/deviantart_905953668_Luke_and_Grogu_in_bamboo.jpg",
                    "image_thumbnail": "http://localhost:8000/media/CACHE/images/images/luke%20skywalker/deviantart_905953668_Luke_and_Grogu_in_bamboo/8784f4d9406a488d6619eb7aa256e1d6.jpg",
                    "upload_time": "04-02-2022",
                    "views": 414,
                    "likes": 0
                  }
                ]
              }
            }
          }
        }
      }
    }
  },
  "components": {
    "schemas": {
      "Category": {
        "type": "object",
        "properties": {
          "id": {
            "description": "category identification number",
            "type": "number"
          },
          "title": {
            "description": "name for the category",
            "type": "string"
          },
          "description": {
            "description": "description for the category",
            "type": "string"
          },
          "image": {
            "description": "URL to image representing the category",
            "type": "string"
          },
          "rank": {
            "description": "position to display the category in the UI",
            "type": "number"
          }
        }
      },
      "Image": {
        "type": "object",
        "properties": {
          "id": {
            "description": "image identification number",
            "type": "number"
          },
          "collection": {
            "description": "category belonging to the given image",
            "type": "string"
          },
          "decription": {
            "description": "image description",
            "type": "string"
          },
          "image": {
            "description": "location of the image resource",
            "type": "string"
          },
          "image_thumbnail": {
            "description": "location of the image thumbnail resource",
            "type": "string"
          },
          "upload_time": {
            "description": "date in which the image was uploaded",
            "type": "string"
          },
          "views": {
            "description": "number of views for the image",
            "type": "number"
          },
          "likes": {
            "description": "number of likes for the image",
            "type": "number"
          }
        }
      }
    }
  }
}
```

</details>

---

### Caching
:pencil2: We will use `@method_decorator(cache_page(60*60*2))` this decorator in order to cache some of our endpoints. As cache_page decorator only works with GET and HEAD responses we will use it only for those two methods. As you can see we are caching our get request for 2 hours. Why specifically this amount of time? Well, it all depends. Yan set it for 5 minutes or 5days but you need to be aware of different things before doing that. First of all, the frequency of updates. Imagine you set a caching time for 5 days but you are refreshing the content of your endpoints quite often, for example, twice a day. It turns out that your users will be able to see these changes only after 5 days. Or there might be another situation. You don't have a huge user base and only 2-3 requests are made daily and there is no need to set a caching time for 5 minutes. That's why before using a cache decorates you have to be aware of it's pros and coins.

---

### Authentication

:pencil2: We have implemented a token-based authentication system. New users will be able to register in the system by providing ```email```, ```password``` and ```name``` fields. Then using his/her email and password will be able to request a token by calling ```/api/user/token/``` endpoint. Token will be generated and returned. Only registered users will be able to edit and create new wallpapers by including ```token``` in the header of the request.


---

## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|API implementation|Shuhkrat Mirrakhimov|20h| 
|API implementation|Savidu Dias|12h| 
|Description of documentation|Savidu Dias|5h| 
|Description of documentation|Mariia Shushakova|4h| 
|Tests implementation|Mariia Shushakova|10h|


