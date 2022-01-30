# RESTful API description
## Overview
---

:pencil2: The gallery-api Web API offers different functionalities, mainly to present and filter various media content (images, video, etc) among the people about topics they are interested in. This resource can be compared to a light version of ‘Instagram’, where users can create their own board with the content they are concerned about. Content is grouped in the one main ‘wall’ (thread) that can be filtered by diverse tags and more narrow topics.

The gallery is accessible to everyone, there is no authorization for viewing it. However, control of the content - post, delete, update can only be done by providing the credentials of a registered user.

This API could exist as part of an online social media environment system where it is responsible for offering entertaining purposes features, (for example, sharing photos from the last trip) that can be included in other components of the social network environment. 
Or as a continuation of the visual addition to any business website (for instance, a portfolio) in order to not overload the functionality with extra heavy content for the main site.
Besides, any content unit will keep track of the views numbers, so it can be used for statistical purposes in some kind of social research.

---


## Main concepts and relations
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


![general_flowchart_CRUD_request](https://github.com/shukhrat121995/gallery-api/blob/main/2022-01-30_15h19_16.png)

---

## API uses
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
