# Important information for Deadline 2

---

# Database design and implementation

## Database design
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe your database. The documentation must include:
<ul>
<li>A name and a short description of each database model. Describe in one or two sentences what the model represents.</li>
<li>An enumeration of the attributes (columns) of each model. Each attribute must include:
	<ul>
		<li>Its type and restrictions (values that can take)</li>
		<li>A short description of the attribute whenever the name is not explicit enough. E.g. If you are describing the users of a "forum", it is not necessary to explain the attributes "name", "surname" or "address" </li>because their meanings are obvious.
		<li>Characteristics of this attribute (e.g. if it is unique, if it contains default values)</li>
	</ul>
</li>
<li>Connection with other models (primary keys and foreign keys)</li>
<li>Other keys</li>
</ul>
You can use the table skeleton provided below

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://dbdesigner.net">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

## Table User
_Table 'User' contains data regarding users, their personal data (name, surname) for profile, and their credentials._
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|serial|NOT NULL|primary key numerical identifier|unique/serial|PK| 
|username|varchar(20)|NOT NULL|unique name of user|unique|| 
|firstname|varchar(20)|NULL|first name|-|| 
|lastname|varchar(50)|NULL|last name|-|| 
|email|varchar(50)|NOT NULL|email|-|| 
|password|varchar(50)|NOT NULL|password|-|| 
|lastLogin|date|NULL|timestamp of last login|-|| 

## Table Category
_Table 'Category' includes data about categories, which user could use during content filtering/sorting. Categories based on title and description of particular categoty._
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|serial|NOT NULL|primary key numerical identifier|unique/serial|PK|
|title|varchar(25)|NOT NULL|title of category filter|unique|| 
|description|varchar(255)|NOT NULL|description of category filter?|-|| 

## Table Wallpaper
_One of the main tables, which responsible for the content of the application. It contains data regarding images, likes, views, some tags for searching content, etc._
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|serial|NOT NULL|primary key numerical identifier|unique/serial|PK|
|user|integer|NOT NULL|FK to the table User|unique|FK - user(table User)| 
|category|integer|NOT NULL|FK to the table Categoty|unique|FK - category(table Category)|
|image|varchar(255)|NOT NULL|link to the image|-|| 
|imageThumbnail|binary|NOT NULL|previw of picture|-|| 
|tags|varchar(255)|NOT NULL|name of tag for searching content|-|| 
|visability|boolean|NOT NULL|true/false visible picture or not|-|| 
|upload_time|date|NOT NULL|timestamp of uploading picture|-|| 
|likes|integer|NOT NULL|numeric value for likes|DEFAULT '0'|| 
|views|integer|NOT NULL|numeric values for views|DEFAULT '0'|| 

## Table Contact
_This table keeps data regarding feedback from other users, so there are no relations to other tables._
|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Links**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|id|serial|NOT NULL|primary key numerical identifier|unique/serial|PK|
|fullname|varchar(255)|NOT NULL|name of user, who leave feedback|-|| 
|message|text|NOT NULL|feedback|-|| 

![DB_diagram](https://github.com/shukhrat121995/gallery-api/blob/main/2022-02-13_18h47_03.png)

---

## Database implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
<li>The ORM models and functions</li>
<li>A <var>.sql dump</var> of a database or the <var>.db file</var> (if you are using SQlite). You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>
<li>If you are using python, the requirements.txt file.</li> 

<li>A README.md file containing:
	<ul>
		<li>All dependencies (external libraries) and how to install them</li>
		<li>Define database (MySQL, SQLite, MariaDB, MongoDB...) and version utilized</li>
		<li>Instructions how to setup the database framework and external libraries you might have used, or a link where it is clearly explained. </li>
		<li>Instructions on how to setup and populate the database.</li>
	</ul>
</li>
<li> If you are using python a `requirements.txt` with the dependencies</li>
</ol>

</bloquote>

</details>

---
## The scripts used to generate our database
```ruby
CREATE TABLE "public.User" (
	"id" serial NOT NULL,
	"username" varchar(20) NOT NULL UNIQUE,
	"firstName" varchar(50),
	"lastName" varchar(50),
	"email" varchar(50) NOT NULL,
	"password" varchar(50) NOT NULL,
	"lastLogin" DATE NOT NULL,
	CONSTRAINT "User_pk" PRIMARY KEY ("id")
) WITH (
  OIDS=FALSE
);

CREATE TABLE "public.Category" (
	"id" serial NOT NULL,
	"title" varchar(25) NOT NULL UNIQUE,
	"description" varchar(255) NOT NULL,
	CONSTRAINT "Category_pk" PRIMARY KEY ("id")
) WITH (
  OIDS=FALSE
);

CREATE TABLE "public.Wallpaper" (
	"id" serial NOT NULL,
	"user" integer NOT NULL,
	"category" integer NOT NULL,
	"image" VARCHAR(255) NOT NULL UNIQUE,
	"imageThumbnail" BINARY NOT NULL,
	"tags" VARCHAR(255) NOT NULL,
	"visibility" BOOLEAN NOT NULL,
	"upload_time" DATE NOT NULL,
	"likes" integer NOT NULL DEFAULT '0',
	"views" integer NOT NULL DEFAULT '0',
	CONSTRAINT "Wallpaper_pk" PRIMARY KEY ("id")
) WITH (
  OIDS=FALSE
);

CREATE TABLE "public.Contact" (
	"id" serial NOT NULL,
	"fullName" varchar(255) NOT NULL,
	"message" TEXT NOT NULL,
	CONSTRAINT "Contact_pk" PRIMARY KEY ("id")
) WITH (
  OIDS=FALSE
);

ALTER TABLE "Wallpaper" ADD CONSTRAINT "Wallpaper_fk0" FOREIGN KEY ("user") REFERENCES "User"("id");
ALTER TABLE "Wallpaper" ADD CONSTRAINT "Wallpaper_fk1" FOREIGN KEY ("category") REFERENCES "Category"("id");
```
---

## Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|Create a database from side applicarion|Shukhrat Mirrakhimov|20h| 
|ORM + schema of DB|Savidu Dias|16h| 
|Documentation|Mariia Shushakova|8h| 
 