# Important information for Deadline 3


:bangbang:&nbsp;&nbsp;**This chapter should be completed by Deadline 3** *(see course information at [Lovelace](http://lovelace.oulu.fi))*

---
<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Chapter summary</strong>
</summary>

<bloquote>
In this section you must implement a RESTful API. <strong>The minimum requirements are summarized in the&nbsp;<a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum Requirements</a>&nbsp;section of the Project Work Assignment. If you do not meet the minimum requirements this section WILL NOT be evaluated. Please, remember that the API should be use a Resource Oriented Architecture</strong>
<h3>CHAPTER GOALS</h3>
<ul>
<li>Implement a RESTful API</li>
<li>Write tests for the API</li>
</ul>
</bloquote>

</details>

---
<details>
<summary>
:heavy_check_mark:&nbsp;&nbsp;&nbsp;&nbsp; <strong>Chapter evaluation (max 21 points)</strong>
</summary>

<bloquote>
You can get a maximum of 21 points after completing this section. More detailed evaluation is provided in the evaluation sheet in Lovelace.
</bloquote>

</details>

---

# RESTful API implementation

## List of implemented resources

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
A list of all resourcess. Each resource should include its URL, a short description and supported methods. You should mark also which is the name of the class implementing the resource (if you have implemented such resource) Consider that you do not need to implement every resource you initially planned. &nbsp; The minimum requirements are summarized in the <a href="https://lovelace.oulu.fi/ohjelmoitava-web/ohjelmoitava-web/pwp-project-work-assignment/#minimum-requirements-and-constraints">Minimum requirements section</a> from the Project work assignment. 

</bloquote>

</details>

---

:pencil2: *List your resources here. You can use the table below for listing resources. You can also list unimplemented resources if you think they are worth mentioning*

|  Resource name       | Resource url | Resource description | Supported Methods    | Implemented |
|:-------------------: |:------------:|:--------------------:|:--------------------:|:-----------:|
|user                  |/api/users/<UserItem>|This resource holds user profile resources|get, put, post, delete|yes, not tested|
|job                   |/api/jobs/<JobItem>|This resource holds users job resources|get, put, post, delete|yes, not tested|
|users                 |/api/users|This resource holds collection of user profiles|get, post|yes, not tested|
|jobs                  |/api/jobs|This resource holds users job resources|get, post|yes, not tested|
|timetable             |/api/jobs/<JobItem>/<TimeTableItem> | This resource holds timetable resources for a specific job | GET, POST, PUT, DELETE |no |

---
*note, urls do not display correctly in viewing format*

## Basic implementation
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The source code for the RESTful API&nbsp;</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to setup and run your server </li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>How to setup the framework.</li>
			<li>How to populate and setup the database.</li>
			<li>How to setup (e.g. modifying any configuration files) and run your RESTful API.</li>
			<li>The URL to access your API (usually <em>nameofapplication/api/version/</em>)=&gt; the path to your application. We mean the entry point, the main endpoint of your API.</li>
		</ul>
	</li>
</ol>
<em>Do not forget to include in the <a href="doc/README.md">README.md</a> file which is the path to access to your application remotely.</em>

<strong>NOTE: Your code MUST be clearly documented. </strong>For each public method/function you must provide: a short description of the method, input parameters, output parameters, exceptions (when the application can fail and how to handle such fail). 
&nbsp;<strong>In addition should be clear which is the code you have implemented yourself and which is the code that you have borrowed from other sources or generated with the help of AI. Always provide a link to the original source. This includes links to the course material.</strong>
</bloquote>

</details>

---
:pencil2: *You do not need to write anything in this section, just complete the implementation.*

---

### RESTful API testing
<details>
<summary>
:computer:&nbsp;&nbsp;&nbsp;&nbsp; <strong>TODO: SOFTWARE TO DELIVER IN THIS SECTION</strong>
</summary>

<bloquote>
<strong>The code repository must contain: </strong>
<ol>
	<li>The code to test your RESTful API (Functional test)
		<ul>
			<li>The code of the test MUST be commented indicating what you are going to test in each test case.</li>
			<li>The test must include values that force error messages</li>
		</ul>
	</li>
	<li>The external libraries that you have used</li>
	<li>We recommend to include a set of scripts to execute your tests.</li>
	<li>A database file or the necessary files and scripts to automatically populate your database.</li>
	<li>A <a href="documents/README.md">README.md</a> file containing:
		<ul>
			<li>Dependencies (external libraries)</li>
			<li>Instructions on how to run the different tests for your application.</li>
		</ul>
	</li>
</ol>
Do not forget to include in the <a href="doc/README.md">README.md</a> the instructions on how to run your tests. Discuss briefly which were the main errors that you detected thanks to the functional testing.

Remember that you MUST implement a functional testing suite. A detailed description of the input / output in the a REST client plugin.

In this section it is your responsibility that your API handles requests correctly. All of the supported methods for each resource should work. You also need to show that invalid requests are properly handled, and that the response codes are correct in each situation.
</bloquote>

</details>

---
:pencil2: *Most important part of this section is completing the implementation. Write down here a short reflection on which are the main errors you have solved thanks to the functional tests.*

---

## REST conformance

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Content that must be included in the section</strong>
</summary>

<bloquote>
Explain briefly how your API meets REST principles. Focus specially in presenting the 4 principles: <strong>Addressability, Uniform interface, Statelessness and Connectedness</strong>. Provide examples (e.g. how does each HTTP method work in your API). 
</bloquote>

</details>

---

:pencil2: <b>Addressability</b>

Each resource is clearly mapped with a good REST style, where each resource is uniquely identifiable by its address. Below is an example of how all and specific jobs (JobItem) are routed (users are stored in the same way):

`"/api/jobs/<job:job>"`

Simple readability, jobs includes all jobs and specific jobs cab be found by the unique "job" parameter.

Same logic applies to each timetable resource in specific jobs:

`"/api/jobs/<job:job>/timetable/<timetable:timetable"`

<b>Uniform interface</b>

All resources are manipulated by only using standard HTTP methods. PATCH method is not used anywhere, leaving only GET, POST, PUT and DELETE. No custom logic is used anywhere, each method for each resource does what one would expect it to do.

One example of each method used below from UserItem, all method instances are very samey for other resources.

```python
    def get(self, user):
        return Database.User.serialize(user)

    def put(self, user):
        if not request.json:
            raise UnsupportedMediaType
        try: 
            validate(request.json, Database.User.json_schema())
        except ValidationError as e:
            raise BadRequest(description=str(e))
        try:
            Database.update_user(user, request.json)
        except IntegrityError:
            raise Conflict(
                description="Something shitty happened"
            )
        return Response(status=204)

    def post(self, user):
        if not request.json:
            raise UnsupportedMediaType
        try: 
            validate(request.json, Database.User.json_schema())
        except ValidationError as e:
            raise BadRequest(description=str(e))
        try:
            Database.insertUser(request.json)
        except IntegrityError:
            raise Conflict(
                description="User with name '{username}' already in service".format(
                    **request.json
                )
            )
        return Response(status=204)

    def delete(self, user):
        if Database.delete_user(user):
            return Response(status=204)
        return Response(status=400)
```

GET is a simple fetch utilizing the identifiable user item (shocker), PUT and POST check the validity of the request before replacing or creating a new instance of the user, and DELETE deletes.
Each HTTP method calls the required database method to achieve it's purpose.

<b>Statelessness</b>

Nothing about the session state is saved on the server/database, conforming with the principle. There is no authentication implementation currently, but in the future an authentication token will be required for each function call that requires it.

All required information to process a request is contained within the request itself.

<b>Connectedness</b>

---

## Extras

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Details on extra features</strong>
</summary>
<bloquote>
This section lists the additional features that will be graded as part of the API but are not required. In addition to implementing the feature you are also asked to write a short description for each. Please, note that you need to **document here** those aspects if you want to be graded. Is not enough to include them in the code. 
</bloquote>

</details>

### URL Converters

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used URL converters</strong>
</summary>
<bloquote>
Write a short rationale of how URL converters are used, including your thoughts on the possible trade-offs. Go through all URL parameters in your API and describe whether they use a converter, what property is used for converting, or why it's not using a converter.
</bloquote>
</details>

---

:pencil2: 
```
Converters are used to get single job and user objects from database in respective endpoints with GET. Converters to url are used when new row is created to db and the flask needs to build the url to something eg. api/jobs/barbery.

api.add_resource(JobItem, "/api/jobs/<job:job>")
api.add_resource(UserItem, "/api/users/<user:user>")


##Converters
class JobConverter(BaseConverter):

    def to_python(self, job_name): # type: ignore #id?
        job = Database.query_job_object({"job_name":job_name})
        if job is None:
            raise NotFound
        return job
    
    def to_url(self, job): # type: ignore
        return job.job_name


class UserConverter(BaseConverter):

    def to_python(self, user_name): # type: ignore #id?
        user=Database.query_user_object({"username":user_name})
        if user is None:
            raise NotFound
        return user

    def to_url(self, user): # type: ignore
        print(str(user))
        return user.username

```
---

### Schema Validation

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you used JSON schema validation</strong>
</summary>
<bloquote>
Write a short description of your JSON schemas, including key decision making for choosing how to validate each field. 
</bloquote>
</details>

---

:pencil2: 
Json schema validation is for job and user json packages. Field validation is in reference to the database datatypes.
```
 @staticmethod
    def json_schema():
        schema = {
            "type": "object",
            "required": ["username", "password","email","address","phone_number","description"]
        }
        props = schema["properties"] = {}
        props["username"] = {
            "description": "Users unique username",
            "type": "string"
        }
        props["password"] = {
            "description": "users password, to be hashed by hashing and salting algo",
            "type": "string"
        }
        props["email"] = {
            "description": "users unique email",
            "type": "string"
        }
        props["address"] = {
            "description": "users address",
            "type": "string"
        }
        props["phone_number"] = {
            "description": "users phonenumber",
            "type": "string"
        }
        props["description"] = {
            "description": "users description, bio",
            "type": "String"
        }
        return schema

@staticmethod
    def json_schema():
        schema = {
            "type": "object",
            "required": ["user_id", "job_description","location","opening_hours","category","user"]
        }
        props = schema["properties"] = {}
        props["user_id"] = {
            "description": "Jobs unique uuserID",
            "type": "string"
        }
        props["job_name"] = {
            "description": "Jobs unique name",
            "type": "string"
        }
        props["job_description"] = {
            "description": "jobs description",
            "type": "string"
        }
        props["location"] = {
            "description": "jobs location",
            "type": "string"
        }
        props["opening_hours"] = {
            "description": "opening_hours",
            "type": "string"
        }
        props["category"] = {
            "description": "category",
            "type": "string"
        }
        props["user"] = {
            "description": "user reference object",
            "type": "object"
        }
        return schema

 ```

---

### Caching

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented server side caching</strong>
</summary>
<bloquote>
Explain your caching decisions here. Include an explanation for every GET method in your API, explaining what is cached (or why it is not cached), and how long is it cached (and why). If you are using manual cache clearing, also explain when it happens.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

### Authentication

<details>
<summary>
:bookmark_tabs:&nbsp;&nbsp;<strong>Fill this section if you implemented authentication</strong>
</summary>
<bloquote>
Explain your authentication scheme here. Describe the authentication requirements for each resource in your API, and your reasoning for the decisions. In addition, provide a plan for how API keys will be distributed, even if the distribution is not currently implemented.
</bloquote>
</details>

---

:pencil2: *Write your text here*

---

# Use of AI
Structuring of the project, commented in source code. -Akseli
---

:pencil: If you have use AI during this deliverable, explain what tool/s you have used and how. 
Consulted about structuring of the project, commented in source code. ChatGPT -Akseli
---

# Resources allocation
|**Task** | **Student**|**Estimated time**|
|:------: |:----------:|:----------------:|
|writing api, fixing db, etc|Akseli Ahonperä|10| 
|database changes, api work, documentation|Tino Marttila|6| 
|api, testing|Miro Sirviö|6| 
|||| 


