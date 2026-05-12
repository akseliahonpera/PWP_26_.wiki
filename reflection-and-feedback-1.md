# Important information for final deadline


:bangbang:&nbsp;&nbsp;**This chapter should be completed by final deadline** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

**Each student should complete one different reflection section**

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section we would like that you reflect about the work you have done during the course.
<h3>SECTION GOALS:</h3>
<ul>
	<li>Reflect about own learning</li>
	<li>Feedback on course instruction</li>
</ul>
Reflection is individual, so each student must fill his/her own reflection section. 

</bloquote>

</details>


---

<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 5 points)</strong>
</summary>

<bloquote>
You can get a maximum of 5 points after completing the Analysis and Reflection section. More information in Lovelace return box for Final deadline.
</bloquote>

</details>

---

# Analysis and reflection

## Student name 
---



:pencil2: Akseli Ahonperä

---
## Future Work
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain how you would improve your RESTful API and your client application. Try to develop the ideas, and explain why each improvement is needed

</bloquote>

</details>

---



:pencil2: I would improve our RESTful API and client application by introducing more methods for data retrieval form the api. Backend as a whole is a little unstable after dockerizing and I am not really sure what is the problem there. Client could be improved by adding more planned functionalities eg. profile management. I had big plans for the auxiliary service so that you could search from map services based on category but I did not have enough time to actually implement them so currently it is just a simple map service service from Nginx. 

---

## Lessons learnt
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Discuss in this section the things that you would have done differently if you started the project after this course ends.

</bloquote>

</details>

---


:pencil2: I would plan the project better and I would learn the framework better to not make useless work at the start. (Did not use the Flask ORM correctly at the start which caused excess work.)
I would choose React for the front end application so it could be easier to offload for the user. Streamlit caused problems with deployment and I wasted so many hours for it by crawling through internet finding solution. The problem was that Streamlit doesnt allow external network connections without certain configurations but even after trying all the different configurations it did not work. What worked was to put it behind Nginx but that raised other problems since I had no idea how to configure Nginx properly for multiple servers. Also there came the problem that for some reason port forwarding caused problems. Also I would develop the aux service parallel to the api to see if things work out better.

---



## Comments about the project
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Comment where you encountered the main difficulties while doing your project work. Discuss about the easiest/most difficult parts of the project. Provide convincing statements.

</bloquote>

</details>

---

:pencil2: Main difficulties of the project were in deployment for me. It is easy to setup singular services and so on but creating docker files, setting up Nginx and planning the networking was a little hassle. Especially due to frustration caused by stuff not working correctly. For some reason something blocked ports which I had forwarded for the Ubuntu server and I can't for the love of god yet understand what was wrong. I am new in using Ubuntu for server stuff like this so I'll probably find out in coming months when knowledge accumulates. 
Easiest part was writing the Flask api code and defining the database tables etc. It was easiest due to familiarity with python, database designing from earlier school work although outgrowing pure SQL for ORM provided some problems.

---

## Comments about the course
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Make sincere comments about the course. How this course could be improved? What should be changed? What should not be changed?


</bloquote>

</details>

---

:pencil2: I liked the course. This course and Embedded systems project -course are first courses in Uni that I have actually being doing something remotely related to working in real software or hardware development team. The materials are great as always in Mika's and Ivan's courses. I like the style of having mid course sessions for returnables because it keeps you on track and so on. If something could be improved I'd think that some short sections about industry standard deployment could be added. Configuring Cloudflare, AWS and so on but they should be as extras. 

---

# Use of AI

**AI is forbidden in this section**

