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



:pencil2: Tino Marttila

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



:pencil2: Our API desperately needs a more larger and more complex database schema to support many features that an actual employment app would need.
My first step would be to rework all the database classes and maybe add different ones if need for those arises. Since this is an API course and not a database course, the state of the db is acceptable for this project.

Streamlit is a great tool for demoing, but falls flat in comparison to actual UI frameworks. I would definitely rebuild the UI with some other library that allows for more freedoms and holds the developers hand less.
On top of that, HTTP requests *desperately* need to be handled on a background thread, which is not something that Streamlit natively supports (as far as im aware)

To omit private data from profiles, users must send a request to a different url (/api/public/users instead of /api/users) to get the public-safe serialized version.
Maybe this would have been better implemented by instead choosing the serializer based on a query parameter instead of adding a new resource. Something I'd consider changing if the app was to ever grow, for a cleaner setup.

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


:pencil2: I would spend a lot more effort in designing and planning the API structure, endpoints and database schema before moving on to implementation.
We did think we did a relatively good job of doing so at the time, but after numerous reworks, additions, editions and refactors, the planning stage could have been executed a lot better.
Not that doing so would have been possible since we lacked the experience and the know-how that this project provided.

However, doing things in a more inefficient and broken way first was a good way to learn *why* the correct way(s) is/are correct,
and the experience of fixing the codebase to fit our more clarified goals will surely stay in my mind when making design decisions around this subject in the future.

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

:pencil2: I found the deployment part of the course the most difficult part by far. I'm not very familiar with networking or linux, so getting our service up and running proved to be a real challenge.
I did manage to do it with the help of course material, but theres still a great deal that I did not manage to understand.

Easiest parts of the project to me were when I had a good idea of what our plan was, and just executing on that by coding.
Looking up documentation and examples often gave me a good starting point, and getting up to speed with implementing specifications was the "easiest" portion of the course,
mainly because I encountered no major roadblocks and managed to find solutions relatively easily.
I did make some mistakes in these implementation phases, but those I managed to fix later on when my understanging of the codebase and what it needed to achieve grew.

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

:pencil2: The course material was extremely good and very helpful to learning, that's easily the biggest positive I can think of regarding this course.

There were some typos scattered all around, some easy and encouraged way to report those would be great (although not needed at all since all typos were minor, just something that bothered me the tiniest bit a couple of times)

I found the course material so good that I didn't feel like attending the live lessons beyond the first one, so I can't comment on the quality of those.
Maybe a small carrot reward for attending live demonstrations/material overviews could be an effective motivator.

Structure of the exercises and devilerables were very good, I felt they compounded information on top of the previously learned very well.
I'm also a fan of the reading material having a bit of a personality every now and then instead of only communicating through informative and academic language, makes the reading more interesting.
That definitely should not change, I would argue that there could be even more non-academic ways of explaining concepts etc.

---

# Use of AI

**AI is forbidden in this section**
