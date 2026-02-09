# Important information for Deadline 2


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 2** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section students must design and implement the database structure (mainly the data model).

In this section you must implement:
<ul>
<li>The database table structure.</li>
<li>The data models (ORM)</li>
<li>Data models access methods (if needed)</li>
<li>Populating the database using the models you have created</li>
<ul>
</bloquote>
<strong>In this section you should aim for a high quality small implementation instead of implementing a lot of features containing bugs and lack of proper documentation.</strong>
<h3>SECTION GOALS:</h3>
<ol>
<li>Understand database basics</li>
<li>Understand how to use ORM to create database schema and populate a database</li>
<li>Setup and configure database</li>
<li>Implement database backend</li>
</ol>
</details>

---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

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

For this section you can use a visual tool to generate a diagram. Be sure that the digram contains all the information provided in the models. Some tools you can use include: <a href="https://www.dbdesigner.net/">https://dbdesigner.net/</a>, <a href="https://www.lucidchart.com/pages/tour/ER_diagram_tool">https://www.lucidchart.com/pages/tour/ER_diagram_tool</a>, <a href="https://dbdiffo.com/">https://dbdiffo.com/</a>

</bloquote>

</details>

---

:pencil2: *The table for a profile can have the following structure (table name: Profile)*

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|int|Auto increment||Not nullable, unique, primary_key||
|username|String|string.len() > 0|Natural language string of the users real name|Not nullable||
|password|String|string.len() > 0|Free chosen password|Not nullable|| 
|address|String|string.len() > 0|Natural language string of the users home address|Not nullable|| 
|phoneNumber|String|string.len() >= 7, valid number format|Integer of the users phone number in the format "040 123 4567"|Not nullable, unique|| 
|email|String|string.len() > 0, valid email format|Natural language string of the users email address|Not nullable, unique|| 
|description|String||Natural language string of any details the user wishes to share about themselves|Nullable|| 
|jobs|||includes all job listings (defined below) that the user owns||db.relationship("JobListing", back_populates="profile", cascade="all, delete")| 
|created|String||Natural language string of any details the user wishes to share about themselves|Nullable|| 
:pencil2: *The table for a job listing can have the following structure (table name: JobListing)* 

|**Name** | **Type**|**Restrictions**|**Description**|**Characteristics** | **Relations**|
|:------: |:-------:|:--------------:|:-------------:|:-----------------: |:--------:|
|Name of the attribute|Attribute type|Values that the type can take|Description of the attribute|Uniquenes, default...| keys and foreign keys|
|id|int|Auto increment||Not nullable, unique, primary_key||
|userID|int|Must reference existing profile.id|Identifier of the Profile which created the job listing|Not nullable|db.foreignKey("profile.id"), db.relationship("Profile", back_populates="jobs")|
|description|String|string.len() > 0|Natural language string of the job descriptiom|Not nullable|| 
|timetable|String||URI to reservation tool, not available currently but slot held|Null|| 
|location|String|string.len() > 0|Natural language string of the city/province the job seeker is located at or is seeking employment|Not nullable|| 
|created|Datetime||Datetime of the time the job listing was created|Not nullable, default=datetime.utcnow|| 
|openingHours|String||User defined string on the typical opening hours|Not nullable|| 
|category|String|string.len() > 0|Category of the field in which the job posting is for|Nullable|| 
|Price|String|string.len() > 0|Pricing information for the job, self determined, variable lenght|Nullable|| 



:pencil2: *Do not forget to include a diagram presenting the relations*
<img width="1135" height="862" alt="kuva" src="https://github.com/user-attachments/assets/06e458e7-569b-4bbf-9410-151bcbe54735" />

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
<li>A <var>.sql dump</var> (or similar data structure) of a database or the <var>.db file</var> (if you are using SQlite). The provided document must contain enough information to replicate your database. You must provide a populated database in order to test your models.</li>
<li>The scripts used to generate your database (if any)</li>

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

:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

# Use of AI

---

:pencil: Used chatgpt to create example records for database insertion testing with query "create me python dictionaries for these 2 cases so i can test these inserts etc". Result can be seen from code in database_ORM.py under comment ###chatGPT

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|Writing database schema/design, diagram|Tino Marttila|3h|
|Schema, Diagram, Programming the database functionalities|Akseli Ahonperä|Glue sniffing 10hrs, productive maybe 4| 
|Schema, Programming, testing|Miro Sirviö|3h| 
|||| 