# Important information for Deadline 1


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 1** *(see course information at [Lovelace](http://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
This chapter must provide a good overview of the Web API that your group is going to develop during the course, and some insight into the (imaginary) microservice architecture it will be a part of. You should not focus in implementation aspects such as database structure,  interfaces or the request/responses formats. We recommend that you look into existing APIs (see Related work below) before writing the description for your own API.

<h3>Chapter GOALS:</h3>
<ol>
<li>Understand what is an API</li>
<li>Describe the project topic API</li>
<li>Describe how the API would be used as part of a larger architecture</li>
</ol>
</bloquote>

</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this Chapter. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API description
## Overview
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>

Describe the API you are going to implement. Also describe the larger imaginary architecture that would exist around that API - while you do not need to implement these other components, they will be helpful in imagining context for your API. Your API will be a component that stores, and offers an interface to, some important data in the larger ecosystem. Think about a larger system, and then take out one key piece to examine - this will be your API.

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a WEB API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: The gallery-api Web API offers different functionalities, mainly to present and filter various media content (images, video, etc) among the people about topics they are interested in. This resource can be compared to a light version of ‘Instagram’, where users can create their own board with the content they are concerned about. Content is grouped in the one main ‘wall’ (thread) that can be filtered by diverse tags and more narrow topics.

The gallery is accessible to everyone, there is no authorization for viewing it. However, control of the content - post, delete, update can only be done by providing the credentials of a registered user.

This API could exist as part of an online social media environment system where it is responsible for offering entertaining purposes features, (for example, sharing photos from the last trip) that can be included in other components of the social network environment. 
Or as a continuation of the visual addition to any business website (for instance, a portfolio) in order to not overload the functionality with extra heavy content for the main site.
Besides, any content unit will keep track of the views numbers, so it can be used for statistical purposes in some kind of social research.

---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: The API permits users to post photos/videos (any other visual content). The gallery contains a list of filters, which allow users to narrow down the visual content. 
Users could view and download the particular visual content, and open it separately. Besides, authorized users could add/delete or update the content of their own gallery.
Moreover, each content unit contains the number of views, which is incremented by clicking on a particular content unit, which can later be used for statistical analysis.

A user has a profile, basic information, activity information (stores, for instance, all the content that was created, updated, deleted like a log). The user history contains information of the last 10 actions and timestamp of actions that were done by the user. Actions that would be nice to track:
* LogIn / Logout
* Add content 
* Edit content (name)
* Delete content
* Downloading of content


---

## API uses
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least two clients or services that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---

:pencil2: 
**Get post**
As with any gallery type service, you can get the particular unit of content via the usual endpoint and GET request.

**Upload post**<br/>
This provides creators with the functionality to upload their art to the site. The API is accessed using a client-side web interface, and users could upload their work through their own devices with the use of this interface.

**Filter posts**<br/>
Apart from viewing all available art on their feed, users can also choose to filter art by various categories, which include the type of art, characters, licensing, etc.

**Download posts**<br/>
All content could be downloaded for all users without authorization.

**View post**<br/>
The function that works mainly for statistical purposes, each click will invoke GET request by incrementing views for a particular post.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection. Provide at least one example client that uses this API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided on the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: Instagram - is an American photo and video sharing social networking service. The app allows users to upload media that can be edited with filters and organized by hashtags and geographical tagging. Posts can be shared publicly or with pre-approved followers. Users can browse other users' content by tags and locations and view trending content. Users can like photos and follow other users to add their content to a personal feed.

Of course, this huge service only resembles our idea. The four types of tools that an Instagram API uses are:
GET: It requests data (specifics or status) from a server. For example, last_name.
POST: It sends modifications from the user to the server. It is just like adding information to the server or adding a new entry.
PUT: It amends existing data.
DELETE: This function erases existing data
### Some experiments with API  Instagram
**Authorization:** 
```ruby
/** send POST request on https://www.instagram.com/accounts/login/ajax/ **/
POST
     https://www.instagram.com/accounts/login/ajax/ 
HEADER
     Content-Type: application/x-www-form-urlencoded
    /** app id can be taken from instagram headers **/
     x-ig-app-id: 1217981644879628
     x-csrftoken: /** previously received csrftoken cookie **/
     cookie: /** all previously received cookie **/
     user-agent: /** previously installed **/
BODY
     username=/** login **/&password=/**passport **/&queryParams={}&optIntoOneTap=false
 /** If the request was successful and we have authorized the json response, we save the cookies returned by the server and userId **/
{"authenticated": true, "user": true, "userId": "****", "loginNonce": "****", "reactivated": true, "status": "ok"}
 /** If the login or password is incorrect json response**/
{"authenticated": false, "user": true, "status": "ok"}
 /** In any other cases, if the response is not in json format and there are redirects (you are doing something wrong) **/
```
**Upload photo:**
```ruby
/** To upload an image, send a POST request **/
/** $microtime get the time in microtime this will be our id photo **/
$microtime = round(microtime(true) * 1000);
POST
      https://www.instagram.com/rupload_igphoto/fb_uploader_' . $microtime
HEADER
      content-type: image/jpg
      x-entity-name: 'fb_uploader_' . $microtime /** id photo **/
      offset: 0
      user-agent: Mozilla/5.0 (iPhone; CPU iPhone OS 11_4_1 like Mac OS X; ru-RU) AppleWebKit/537.36 (KHTML, like Gecko)  Version/11.4.1 Mobile/15G77 Safari/537.36 Puffin/5.2.2IP
      x-entity-length: filesize($file_temp) /** Size photo**/
      x-instagram-rupload-params: {"media_type":1,"upload_id":"' . $microtime . '","upload_media_height":' . $height . ',"upload_media_width":' . $width . '}
     x-csrftoken: /** previously received cookie csrftoken **/
     x-ig-app-id: 1217981644879628
     cookie: /** all received cookie **/
BODY
     /** No parameters, body should contain only photo**/
     file_get_contents(realpath($file_temp))
/** Successful response from server json **/
{"upload_id":"id photo $microtime", "status":"ok" ...}
 
/** This is not all, we just uploaded a photo, now it needs to be published: **/
 
POST
       https://www.instagram.com/create/configure/
HEADER
      content-type: application/x-www-form-urlencoded
      user-agent: Mozilla/5.0 (iPhone; CPU iPhone OS 11_4_1 like Mac OS X; ru-RU) AppleWebKit/537.36 (KHTML, like Gecko)  Version/11.4.1 Mobile/15G77 Safari/537.36 Puffin/5.2.2IP
      x-csrftoken: 
      x-ig-app-id: 1217981644879628
      cookie: 
BODY
      upload_id=$microtime&caption={text, hashtags}&usertags=&custom_accessibility_caption=&retry_timeout=
/** A successful response from the server in json should contain */
{"status":"ok", "media":{"id":"***", ...}}
```

---


## Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Creating a repository|Shukhrat Mirrakhimov|0.5h| 
|Working on overview and general concept|Shukhrat Mirrakhimov|7h| 
|Description of API concept|Savidu Dias|8h| 
|Related work research|Mariia Shushakova|8h| 
