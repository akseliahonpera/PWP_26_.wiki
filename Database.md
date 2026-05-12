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

User table
Name | Type | Restrictions | Description | Characteristics | Relations
-- | -- | -- | -- | -- | --
Name of the attribute | Attribute type | Values that the type can take | Description of the attribute | Uniqueness, default... | Keys and foreign keys
id | int | Auto increment |   | Not nullable, unique, primary_key |  
username | String(32) | string.len() > 0, string.len() ≤ 32 | Unique identifier username chosen by the user | Not nullable, unique |  
password | String(255) | string.len() > 0, string.len() ≤ 255 | Hashed password string | Not nullable |  
email | String(63) | string.len() > 0, string.len() ≤ 63, valid email format | Email address of the user | Not nullable |  
address | String(63) | string.len() > 0, string.len() ≤ 63 | Natural language string of the user's home address | Not nullable |  
phone_number | String(31) | string.len() ≥ 7, string.len() ≤ 31 | User's phone number | Not nullable |  
description | Text(255) | string.len() ≤ 255 | Natural language string of any details the user wishes to share about themselves | Not nullable |  
created | DateTime |   | Datetime of when the user account was created | Not nullable, default=datetime.now |  
job | Relationship |   | All job listings owned by this user | Cascade all, delete-orphan | db.relationship("Job", cascade="all,delete-orphan", back_populates="user")
api_key | Relationship |   | API key associated with this user | Single record (uselist=False), cascade all, delete-orphan | db.relationship("ApiKey", back_populates="user", uselist=False, cascade="all,delete-orphan")

Job table
Name | Type | Restrictions | Description | Characteristics | Relations
-- | -- | -- | -- | -- | --
Name of the attribute | Attribute type | Values that the type can take | Description of the attribute | Uniqueness, default... | Keys and foreign keys
id | int | Auto increment |   | Not nullable, unique, primary_key |  
username | String(32) | Must reference existing User.username | Identifier of the User which created the job listing | Not nullable | db.ForeignKey("User.username", ondelete="CASCADE"), db.relationship("User", back_populates="job")
job_name | String(63) | string.len() > 0, string.len() ≤ 63 | Name of the job listing | Not nullable, unique |  
job_description | String(255) | string.len() > 0, string.len() ≤ 255 | Natural language string of the job description | Not nullable |  
location | String(63) | string.len() > 0, string.len() ≤ 63 | Natural language string of the city/province the job seeker is located at or is seeking employment | Not nullable |  
latitude | String(31) | string.len() ≤ 31 | Latitude coordinate of the job location | Not nullable |  
longitude | String(31) | string.len() ≤ 31 | Longitude coordinate of the job location | Not nullable |  
created | Datetime |   | Datetime of the time the job listing was created | Not nullable, default=datetime.now |  
opening_hours | String(63) | string.len() ≤ 63 | User defined string on the typical opening hours | Not nullable |  
category | String(31) | string.len() > 0, string.len() ≤ 31 | Category of the field in which the job posting is for | Not nullable |  
timetable | Relationship |   | URI/reference to reservation tool, not available currently but slot held | Cascade all, delete-orphan | db.relationship("Timetable", cascade="all,delete-orphan", back_populates="job")

Timetable table
Name | Type | Restrictions | Description | Characteristics | Relations
-- | -- | -- | -- | -- | --
Name of the attribute | Attribute type | Values that the type can take | Description of the attribute | Uniqueness, default... | Keys and foreign keys
id | int | Auto increment |   | Not nullable, unique, primary_key |  
job_name | String(63) | Must reference existing Job.job_name | Identifier of the Job this timetable slot belongs to | Not nullable | db.ForeignKey("Job.job_name", ondelete="CASCADE"), db.relationship("Job", back_populates="timetable")
title | String(63) | string.len() > 0, string.len() ≤ 63 | Title of the timetable slot/resource | Not nullable, unique |  
start_time | DateTime |   | Start time of the timetable slot | Nullable |  
end_time | DateTime |   | End time of the timetable slot | Nullable |  
is_booked | Boolean | True / False | Indicates whether the slot has been booked | Not nullable |  
created | DateTime |   | Datetime of when the timetable slot was created | Not nullable, default=datetime.now |  

Apikey table
Name | Type | Restrictions | Description | Characteristics | Relations
-- | -- | -- | -- | -- | --
Name of the attribute | Attribute type | Values that the type can take | Description of the attribute | Uniqueness, default... | Keys and foreign keys
id | int | Auto increment |   | Not nullable, unique, primary_key |  
key | String(64) | string.len() ≤ 64 | The API key string used for authentication | Not nullable, unique |  
user_id | int | Must reference existing User.id | Identifier of the User this API key belongs to | Nullable | db.ForeignKey("user.id")
admin | Boolean | True / False | Indicates whether this API key has admin privileges | default=False |  
user | Relationship |   | The User associated with this API key | Single record (uselist=False) | db.relationship("User", back_populates="api_key", uselist=False)


:pencil2: *Do not forget to include a diagram presenting the relations*
<img width="1440" height="1492" alt="kuva" src="https://github.com/user-attachments/assets/6f8f04e9-d51b-4199-8401-3f4b7f2d4805" />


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

:pencil: Used chatgpt to create example records for database insertion testing with query "create me python dictionaries for these 2 cases so i can test these inserts etc". Result can be seen from code in database_ORM.py under comment ###chatGPT Used Claude-sonnet 4.6 to update ER diagram. 

---

# Resources allocation 
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|||| 
|Writing database schema/design, diagram|Tino Marttila|3h|
|Schema, Diagram, Programming the database functionalities|Akseli Ahonperä|Glue sniffing 10hrs, productive maybe 4| 
|Schema, Programming, testing|Miro Sirviö|3h| 
|||| 