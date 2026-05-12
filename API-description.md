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

Describe the API briefly and comment what is the main functionality that it exposes. Focus in the API not in any specific application that is using this API. Take into account that in the end, a Web API is an encapsulated functionality as well as the interface to access that functionality. Remember that your API is just one part of a larger machine. It does not need to do everything. There will be other components in the system to do those things. This course focuses on creating a small API in detail - thinking too big from the start will drown you in work later. 

A really short version of an overview for the RESTful Web API could be: 

<em>“The discussion forum Web API offers different functionalities to structure non-real-time conversations among the people of a group about topics they are interested in certain topic. Messages are grouped in Threads, that at the same time are grouped in Topics. The messages are accessible to anyone, but posts can only be created by providing credentials of a registered user [...] This API could exist as part of an online learning environment system where it is responsible for offering discussion forum features that can be included in other components of the learning environment. For example, a programming task (managed by a different component) can include its own discussion board managed by the discussion forum API[...]“</em>

</bloquote>

</details>

---

:pencil2: 
This web API provides ability to post a job listings to a web service, manage them and retrieve them. Posting requires profile which can be created and managed with the API.
"Job" in this context means that a person who is profile owner is selling their services. For example a hairdresser named Mike posts their job through the API to the database. Now clients who are searching for a hairdresser service can see the "job" listing by Mike.  
All listed jobs in related database are accessible through API. From this API clients (primarily being services which advertise job postings) can pull job posting data. Jobs are sorted by the desired industry set by the poster, as well as (optionally) experience amount in the field, previous ratings and so on. Jobs are accessible without authorization to all. Only authorized (registered users) can post jobs.

This API could exist as a part of an job marketplace web service where people can share their entrepreneurship services(not sure if this is a correct term) to other people.
Job marketplaces could use the API to allow users post their own job listings to the marketplace and manage their listing.




---


## Main concepts and relations
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
<strong>Identify and define</strong> the <strong>main concepts</strong> and describe the <strong>relations</strong> among them textually. Roughly, a concept is a real-world entity that is expected to be of interest to users or other services. This section will be a guideline for choosing your resources to implement in Deadline 3. Students should remember that some of the concepts might not be a resource by themselves, but just a part of it (resource property). In this section, students should not describe the RESTful resources, but identify which are the main ideas of the API. Do not forget to include the relations among the concepts.

A description of the main concepts for the Forum API could be: 

<em>"The API permits users send messages. The forum contains a list of categories and a list of users. Each category specifies a name, a description and a thread. A thread is [...]The forum may contain 0 or more categories… Each category may have 0 or more threads… Users can write and read messages to a forum thread. A user has a profile, basic information, activity information (stores, for instance, all the messages sent by a user, the messages marked as favorites). [...]The user history contains information of the last 30 messages sent by the user.[…]"</em>

Include a diagram which shows the relations among concepts.

This section is important because it outlines the concepts that you will later implement. In particular, the diagram defined here will follow you throughout the project report and you will be adding more details to it. 


</bloquote>

</details>

---

:pencil2: 

API database contains job listings grouped by industry. 
API database contains profiles of registered users.

Main concepts:

Registered user: 
- Registered user has a profile which identifies themselves with basic information. 
- Registered user can modify or delete their profile. 
- Registered user can post a job listing, modify their job listing or delete it. 
- Registered user can upload more job listings than one.
- Registered user and their posted jobs reference each other by identifier. 


Un-registered user: 
- Unregistered user can view jobs and their timetables.

Job listing:
- Jobs are created by registered users.
- Job listing contains information about the service provided by the registered user.
- As aforementioned, job listing references the registered user in the listing information.

Timetable:
- Holds information about job availability.

Client can query job listings by: industry category, location, availability.
<img width="1276" height="711" alt="kuva" src="https://github.com/user-attachments/assets/898c7c40-7e1c-478d-a9a7-ed6558a42ebd" />




Following graph illustrates the architecture of the API and database.

<img width="476" height="643" alt="kuva" src="https://github.com/user-attachments/assets/9e2e087c-3ed5-486b-ab7e-fe2900f955af" />


Profiles and job listings are comprised of the data listed below.
Profile contains information:
- Name
- Address
- Phone number
- Email
- Optional description
- Owned jobs

Job listing contains information: 
- Uploader(registered user)
- Job description
- Timetable
- Location
- Timestamp of posting
- Availability
- Category
- Recommendations


---

## API consumers
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Describe at least one client and one service that could use your Web API. You must explain here what is the functionality provided by the client/service, and how it uses the Web API to implement this functionality. 
</bloquote>

</details>

---
:pencil2:
Let's imagine a service with the sole purpose of connecting two groups of people: freelance workers, and labor seekers. This service would create job postings out of our API data and display them to a publicly available site for labor seekers to use.

A service of this type would benefit greatly from being able to pull data from our API, since that would mean that they do not have to attract their own freelancers;
instead, they get to utilize an already established platform with a userbase. All that is left for the service provider to do is to display the data provided by us in a way they deem satisfactory for their use case.

From the job seekers perspective, this API is a great centralized way to have their details in one place and have them exported elsewhere.
Another type of feasible service would be a front-end application for editing user- and job details on the database, utilizing our API for access to the mutable, exposed variables that the user is authorized to.

A machine-to-machine example could utilize a client using our API autonomously to refresh the newest job listings and potentially update old ones, keeping the service very up-to-date with the current state of the database data.



## Related work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Find at least one API that resembles the functionality provided by yours. Provide a link to the API documentation. Explain in detail the functionality provided by the API. Classify the API according to its type (RPC, CRUD REST, pure REST, hypermedia driven ...) justifying your selection with examples from the API. 

Finally, provide at least one example client that uses this API explaining a bit what it is doing and how it is using the API.

The purpose of this task is to get more familiar with what an API is. This will be helpful in describing your own API. Therefore, it is recommended to do this section after you have decided the topic of your project but before writing your API description.
</bloquote>

</details>

---



:pencil2: 
City of Vantaa has a similar REST API, that can be used to fetch jobs based on different parameters, like: field, distance from location, and application period ending date. The API is used in the recruitment system of City of Vantaa. Sample query and response can be seen below. Classification: This API can be classified as REST API. It stateless, it is built around resources and built with the principle that requests (GET, POST, PUT, DELETE) result in same predictive consequences. 

![apiTest](https://github.com/user-attachments/assets/e0c77f4a-c0a5-4ba7-bd45-6758844311d6)

Job API for City of Vantaa vacancies:
https://avoindata.suomi.fi/data/en_GB/dataset/vantaan-avoimet-tyopaikat-rajapinta

Sample queries can be found from here: 
https://gis.vantaa.fi/rajapinnat/tyopaikat

Recruitment system of City of Vantaa:
https://vantaa.rekrytointi.com/paikat/index.php?o=A_SJ&list=1


---

# Use of AI

---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 

---


# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|overview, Main concepts and relations|Akseli Ahonperä|6h| 
|Overview, API consumers |Tino Marttila|4.5h| 
|planning, related work|Miro Sirviö|5h| 
|||| 
|||| 