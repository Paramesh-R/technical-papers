# Django Review Points
## Settings file

### What is secret key?
- SECRET_KEY is a unique, secret string used by Django for security-related operations.
  - Sign Session data
  - Protect cookies from tampering
  - Generate secure tokens.
  - Protect password reset links.
  

### What are the default Django apps inside it? Are there more?
Django provides several built-in apps by default in INSTALLED_APPS inside settings.py.


|App|Purpose|
|---|---|
|django.contrib.admin|Provides the Django Admin interface|
|django.contrib.auth|Handles User authentication and Permissions|
|django.contrib.contenttypes|Tracks models and their content types|
|django.contrib.sessions|Manages user sessions|
|django.contrib.messages|Display temporary notification messages.|
|django.contrib.staticfiles|Manages static files like CSS, Javascript and images|


Django provides additional built-in apps and modules that you can enable when needed.

Example:
|App|Purpose|
|--|--|
|django.contrib.sites|Manages multiple websites within one project|
|django.contrib.sitemaps|Helps generate XML sitemaps.|
|django.contrib.humanize|Provides human-friendly formatting of data|
|django.contrib.redirects|Manages URL redirects|

Note: These additional apps are not enabled by default. You can add them to INSTALLED_APPS when required.

Third party Django apps developed by the community.These apps provide additional functionality without building everything from scratch.
|App|Purpose|
|-----|-----|
|Django REST FrameWork (DRF)|Building REST APIs|
|django-allauth|User registration, login, social authentication|
|django-filter|Filter database records|
|django-cors-headers|Handling Cross-Origin Resource Sharing (CORS)|
|Celery|Handling background tasks|
|django-debug-toolbar|Debugging and performance analysis|
|django-crispy-forms|improving form rendering|
|django-extensions|Provides additional Django management commands|
|Pillow|Image processing and image field support|

### What is middleware? What are different kinds of middleware? Read up a little on each security issue.
Middleware is a component that processes HTTP requests before they reach the view and processes HTTP responses before they are sent back to the browser.

Middleware acts as a security and processing layer between the browser and Django views.

Built-in Middlewares

|Middleware|Purpose|
|--|--|
|SecurityMiddleware|Provides security-related protections|
|SessionMiddleware|Manage User sessions|
|commonMiddleware|Handles common request and response operations|
|CsrfviewMiddleware|Protects against CSRF attacks.|
|AuthenticationMiddleware|Identifies logged-in user.|
|MessageMiddleware|Manages temporary messages|
|XFrameOptionMiddleware|Protects against clickjacking|

These are configured in MIDDLEWARE inside settings.py

#### DJANGO SECURITY ISSUES:
#### 1. CSRF (Cross-Site Request Forgery)
- An attacker tricks a logged-in user into performing an unwanted action on a website without their knowledge.
-   Example: You are logged into a banking website. An attacker tricks your browser into submitting a money transfer request.
-   Django Protection: ```CsrfViewMiddleware``` verifies CSRF tokens in requests containing unsafe methods.
  
#### 2. XSS (Cross-Site Scripting)
- An attacker injects malicious Javascript into a webpage, which may execute in another user's browser.
- Example: An attacker submits malicious JAvascript as a comment. Other users viewing that comment may execute the script.
- Django protection: Django templates automatically escape HTML in normal variable output. Avoid making untrusted content as safe.

### 3. SQL Injection
- An attacker inserts malicious SQL commands into input fields to access or modify database information.

- Example: An attacker enters malicious SQL instead of a username to manipulate a database query.

- Django Protection: Use Django ORM and parameterized queries instead of constructing SQL queries using string concatenation.
  
### 4. Clickjacking
- An attacker tricks users into clicking hidden or disguised elements on a webpage.

- Example: A malicious website places an invisible banking button over a seemingly harmless button.

- Django protection: XFrameOptionsMiddleware helps prevent other websites from embedding your website inside frames.

### 5. Session Hijacking
- An attacker steals a user's session identifier and uses it to impersonate that user.

- Example: An attacker obtains your session cookie and uses it to access your account.

- Django protection: Use HTTPS, secure session cookies and appropriate session expiration settings.
### 6. Host Header Attacks
- An attacker manipulates the HTTP Host header to make an application generate malicious URLs or behave unexpectedly.

- Django protection: Configure ALLOWED_HOSTS in settings.py to specify trusted hostnames.
### 7. HTTPS / SSL Attacks
- When a website uses HTTP instead of HTTPS, attackers may intercept or modify data transferred between the browser and server.

- Example: An attacker on a public Wi-Fi network intercepts login credentials.

- Django protection: Use HTTPS and configure SecurityMiddleware with appropriate security settings such as SECURE_SSL_REDIRECT and HSTS.
### 8. Denial of Service (DoS)
- An attacker sends a large number of requests or uploads huge files to overload the server, making the website unavailable to legitimate users.

- Example: Sending thousands of requests to a website until it becomes unresponsive.

**Protection:** Apply request rate limits, upload size restrictions and infrastructure-level protections.

----
### Read up on Django Security
Django Security
Django provides several built-in security features to protect web applications against common attacks.

The main goal of Django security is to protect:
- User information.
- Passwords and authentication.
- Database records.
- Sessions and cookies.
- Communication between browser and server.

A. Cross-Site Request Forgery (CSRF)
- Tricks a logged-in user into performing unwanted actions.
- Django uses CsrfViewMiddleware to protect against CSRF.
- Use {% csrf_token %} inside HTML forms that submit POST requests.

B. Cross-Site Scripting (XSS)
- Attackers inject malicious JavaScript into webpages.
- Django automatically escapes variables in templates.
- Avoid using safe on untrusted user input.

C. SQL Injection
- Attackers inject malicious SQL queries through user inputs.
- Django ORM protects against SQL injection by using parameterized queries.
- Avoid constructing SQL queries through string concatenation.

D. Clickjacking
- Tricks users into clicking hidden or disguised elements.
- Django provides XFrameOptionsMiddleware.
- It helps prevent your website from being embedded in another website's frame.

E. HTTPS and SSL
- HTTPS encrypts communication between the browser and server.
- It helps protect sensitive information such as passwords and session cookies.
- Django provides security settings to enforce HTTPS.

F. Host Header Validation
- Attackers manipulate the HTTP Host header to make Django generate incorrect or malicious URLs.
- Django validates hostnames using ALLOWED_HOSTS in settings.py.
ALLOWED_HOSTS = ['example.com', 'www.example.com']



G. Session Security
- Sessions store information about a user's interaction with the website.
- Attackers may try to steal session IDs and impersonate users.
- Django provides session management and secure cookie settings.

H. File Upload Security
- Attackers may upload malicious files or extremely large files.
- Validate uploaded file types and sizes.
- Store uploaded files safely and avoid executing uploaded content.

**2. Important Security Settings in Django**

These settings are generally configured in settings.py.

|Setting|	Purpose|
|--|--|
|SECRET_KEY|	Protects cryptographic signing operations.|
|DEBUG|	Should be False in production.|
|ALLOWED_HOSTS|	Specifies permitted hostnames.|
|SECURE_SSL_REDIRECT|	Redirects HTTP requests to HTTPS.|
|SESSION_COOKIE_SECURE|	Sends session cookies only over HTTPS.|
|CSRF_COOKIE_SECURE|	Sends CSRF cookies only over HTTPS.|
|SECURE_HSTS_SECONDS|	Enables HTTP Strict Transport Security for a specified duration.|
|X_FRAME_OPTIONS|	Controls whether the website can be displayed inside frames.|

**3. Django Security Check**

Django provides a command to check common security-related deployment issues.
python manage.py check --deploy


It identifies potential security configuration problems before deployment.
4. Important Points to Remember
1. Never expose your SECRET_KEY.
2. Never keep DEBUG = True in production.
3. Always configure ALLOWED_HOSTS.
4. Use HTTPS in production.
5. Never trust user input.
6. Use Django ORM to avoid SQL injection.
7. Use CSRF protection for forms.
8. Validate uploaded files.
9. Never use Django's development server in production.
---
1. CSRF (Cross-Site Request Forgery)
Meaning: Tricks an authenticated user into performing an unwanted action on a website without their knowledge.

Example: You are logged into a banking website. An attacker tricks your browser into submitting a money transfer request.

Django protection:
- CsrfViewMiddleware
- Use {% csrf_token %} inside POST forms.
- Django validates the CSRF token before processing the request.
2. XSS (Cross-Site Scripting)
Meaning: An attacker injects malicious JavaScript into a webpage, which executes in another user's browser.

Example: An attacker adds malicious JavaScript in a comment section. When another user views the comment, the script executes.

Django protection:
- Django automatically escapes variables in templates.
- Avoid using |safe with untrusted user input.
- Validate and sanitize user-generated HTML when necessary.
3. Clickjacking
Meaning: Tricks users into clicking hidden or disguised elements on a webpage.

Example: An attacker places an invisible banking website button over a harmless-looking button. When the user clicks it, an unwanted banking action may occur.

Django protection:
- XFrameOptionsMiddleware
- X_FRAME_OPTIONS = 'DENY' prevents your website from being embedded in frames.
4. Other Django Security Middleware
Apart from the above, Django provides these built-in middleware:

|Middleware|	Purpose|
|--|--|
|SecurityMiddleware|	Provides HTTPS redirects, HSTS and other security protections.|
|SessionMiddleware|	Manages user sessions.|
|AuthenticationMiddleware|	Identifies the currently logged-in user.|
|CommonMiddleware|	Handles common operations like URL normalization.|
|MessageMiddleware|	Manages temporary notification messages.|
|LocaleMiddleware|	Handles language preferences for users.|
|GZipMiddleware|	Compresses responses to reduce response size.|

Other important security mechanisms

|Security mechanism| 	Purpose|
|--| --|
|ALLOWED_HOSTS|	Prevents requests with untrusted hostnames.|
|SECRET_KEY|	Used for cryptographic signing.|
|Password| Hashing	Stores passwords securely instead of storing plain-text passwords.|
|Secure| Cookies	Helps protect session and CSRF cookies.|
|HTTPS|	Encrypts communication between browser and server.|


Remember for interviews:
- CSRF → Tricks users into performing unwanted actions.
- XSS → Injects malicious scripts into webpages.
- Clickjacking → Tricks users into clicking hidden elements.
- SQL Injection → Manipulates database queries.

### What is (WSGI)[https://en.wikipedia.org/wiki/Web_Server_Gateway_Interface]?

WSGI (Web Server Gateway Interface) is a standard interface that allows a Python web application (like Django) to communicate with a web server.

In simple words: WSGI acts as a bridge between the web server and the Django application.

How does it work?
Browser (HTTP Request) -> Web Server(Example: Gunicorn) -> WSGI (Communication interface) ->
Django Application (Processes request and generates response)


###  What is ASGI?
ASGI (Asynchronous Server Gateway Interface) is the newer interface that supports both synchronous and asynchronous communication.

|WSGI	|ASGI|
|---| ---|
|Primarily synchronous|	Supports synchronous and asynchronous applications|
|Traditional HTTP request-response|	Supports HTTP, WebSockets and more|
|Uses wsgi.py|	Uses asgi.py|

Interview takeaway: WSGI is a standard interface that enables Python web servers and web applications like Django to communicate with each other.

----

## Models file

### What is on_delete=models.CASCADE?
on_delete=models.CASCADE is used with a ForeignKey to define what happens when the referenced (parent) object is deleted.

Example:
```python
class Question(models.Model):
    question_text = models.CharField(max_length=200)

class Choice(models.Model):
    question = models.ForeignKey(
        Question,
        on_delete=models.CASCADE
    )
```

Other on_delete options:
|Option|	Behaviour|
|---| ---|
|CASCADE|	Deletes related objects.|
|PROTECT|	Prevents deletion if related objects exist.|
|RESTRICT|	Prevents deletion in certain related-object situations.|
|SET_NULL|	Sets ForeignKey to NULL. Requires null=True.|
|SET_DEFAULT|	Sets ForeignKey to its default value.|
|SET|(value)	Sets ForeignKey to a specified value or callable result.|
|DO_NOTHING|	Takes no action. Database constraints may cause an error.|

### A broad understanding of Fields and Validators available to you
Fields define what type of data a model can store in the database.

Common Django Model Fields

|Field|	Purpose	|Example|
|---| ---| ---|
|CharField|	Stores short text.	|Name|
|TextField|	Stores large text.	|Description|
|IntegerField|	Stores integers.	|Age|
|FloatField|	Stores floating-point numbers.	|Rating|
|DecimalField|	Stores precise decimal values.	|Price|
|BooleanField|	Stores True/False.	|Is_active|
|DateField|	Stores date.	|DOB|
|DateTimeField|	Stores date and time.	|Created_at|
|EmailField|	Stores email addresses.	|Email|
|URLField|	Stores URLs.	|Website|
|FileField|	Stores file references.	|Documents|
|ImageField|	Stores image references.	Profile |picture|
|ForeignKey|	Creates a many-to-one relationship.	Question and |Choice|
|OneToOneField|	Creates a one-to-one relationship.	User and |Profile|
|ManyToManyField|	Creates a many-to-many relationship.	Students and |Courses|
|JSONField|	Stores JSON data.	|Configuration|


Validators are functions that check whether a value satisfies specific conditions.

Django provides built-in validators.

|Validator|	Purpose|
|---| ---|
|MinValueValidator|	Checks minimum value.|
|MaxValueValidator|	Checks maximum value.|
|MinLengthValidator|	Checks minimum length.|
|MaxLengthValidator|	Checks maximum length.|
|EmailValidator|	Validates email format.|
|URLValidator|	Validates URL format.|
|RegexValidator|	Validates using a regular expression.|


Example:
```python
from django.db import models
from django.core.validators import MinValueValidator, MaxValueValidator

class Student(models.Model):
    age = models.IntegerField(
        validators=[
            MinValueValidator(18),
            MaxValueValidator(60)
        ]
    )

```
Here, the age must be between 18 and 60 when model validation is performed.

Important: Validators are not automatically executed whenever you call save(). Use full_clean() or form/model-form validation to execute them.

### Understanding the difference between Python module and Python class?

|Python Module|	Python Class|
|--- |---|
|A Python file (.py).|	A blueprint for creating objects.|
|Contains functions, classes and variables.|	Contains attributes and methods.|
|Used to organize code.	|Used to represent objects and their behaviour.|
|Imported using import.	|Objects are created using the class.|

Example:
Consider a file named student.py.

```python
# student.py (Module)
  class Student:  # Class
      def __init__(self, name):
          self.name = name

      def display(self):
          print(self.name)
  Using the module:
  import student

  s1 = student.Student("John")
  s1.display()
```
  ```
  Output:
  John
  ```
In simple words:
- Module → A Python file that organizes code.
- Class → A blueprint used to create objects.
Django connection: models.py is a Python module, and Question and Choice inside it are Python classes. Each model class represents a database table.

---
## Django ORM

### Using ORM queries in Django Shell
ORM (Object Relational Mapper) allows us to interact with the database using Python code instead of writing SQL queries.

Django ORM converts Python operations into SQL queries.
Open Django Shell
python manage.py shell


Import your model:
from polls.models import Question, Choice


Common ORM Queries

|ORM Query	|Purpose|
|--- |---|
|Question.objects.all()|	Retrieves all records.|
|Question.objects.get(id=1)|	Retrieves a single record.|
|Question.objects.filter(id=1)|	Retrieves records matching a condition.|
|Question.objects.exclude(id=1)|	Excludes matching records.|
|Question.objects.create(...)|	Creates a record.|
|Question.objects.count()|	Counts records.|
|Question.objects.first()|	Retrieves the first record.|
|Question.objects.last()|	Retrieves the last record.|
|Question.objects.order_by('id')|	Sorts records in ascending order.|
|Question.objects.order_by('-id')|	Sorts records in descending order.|
|Question.objects.update(...)|	Updates records.|
|Question.objects.delete()|	Deletes records.|

Example
Question.objects.filter(question_text__contains="Python")


Retrieves questions whose text contains "Python".

Important:
- get() returns one object and raises an exception if no object or multiple objects match.
- filter() returns a QuerySet, even if no records match.

### Turning ORM to SQL in Django Shell

Django ORM internally generates SQL queries.

We can inspect the generated SQL using .query.

Example:
```python
questions = Question.objects.filter(id=1)

print(questions.query)
```

Possible SQL output:
```sql
SELECT * FROM polls_question
WHERE id = 1;
```

Another example:
```python
Question.objects.filter(
    question_text__contains="Python"
).query
```

This displays the SQL generated by Django.

Note: ```.query``` works with QuerySets, not individual model objects returned by ```get()```.

You can also use ```connection.queries``` to inspect executed SQL queries when query logging is enabled (for example, with ```DEBUG = True```).

### What are Aggregations?
Aggregation is used to perform calculations on a group of database records and return a single result.

Common aggregation functions:
- Count() – Counts records.
- Sum() – Calculates total.
- Avg() – Calculates average.
- Max() – Finds maximum value.
- Min() – Finds minimum value.
Django provides aggregation through aggregate().


Example
```python
from django.db.models import Count, Avg

Question.objects.aggregate(
    total=Count('id'),
    average_id=Avg('id')
)

```
Possible output:
`{'total': 10, 'average_id': 5.5}`


### What are Annotations?

Annotation is used to calculate additional values for each record in a QuerySet.

Django provides annotations through annotate().

Example

Suppose each Question has multiple Choices.

```Python
from django.db.models import Count

questions = Question.objects.annotate(
    total_choices=Count('choice')
)
```

Now each Question object contains an additional attribute called `total_choices`.

Access it:
```python
for question in questions:
    print(question.question_text, question.total_choices)
```

**Aggregation vs Annotation**

|Aggregation|	Annotation|
|---- |----|
|Returns a summary result.	|Adds calculated values to each record.|
|Uses aggregate().	|Uses annotate().|
|Usually returns a dictionary.	|Returns a QuerySet.|
|Example: Total number of questions.	|Example: Number of choices for each question.|

**Easy way to remember:**
- Aggregation → One overall result.
- Annotation → One calculated result per record.

### What is a migration file? Why is it needed?
A migration file records changes made to Django models and describes how those changes should be applied to the database.

Example: 
Initially, your Student model has:
```python
class Student(models.Model):
    name = models.CharField(max_length=100)
```

Later, you add an age field:
```python
class Student(models.Model):
    name = models.CharField(max_length=100)
    age = models.IntegerField()
```

Django needs to update the database table to include the new column.

**Migration Commands**

- Step 1: Create migration file

  ``` bash
  python manage.py makemigrations
  ```

  This generates a migration file inside the app's migrations folder.

- Step 2: Apply migration
  ```bash
  python manage.py migrate
  ```

  This applies the changes to the database.

**Why are migrations needed?**
1. To create database tables.
2. To add or remove columns.
3. To modify existing fields.
4. To maintain database schema changes.
5. To share database structure changes with other developers.

**Remember:**
- makemigrations → Creates migration files.
- migrate → Applies migration files to the database.

### What are SQL transactions? (non ORM concept)
A SQL transaction is a group of database operations treated as a single unit.

Either all operations succeed, or none of them are applied.
Example: Bank Money Transfer
Suppose you transfer ₹1,000 from Account A to Account B.

Two operations are required:
1. Deduct ₹1,000 from Account A.
2. Add ₹1,000 to Account B.

```SQL
BEGIN TRANSACTION;

UPDATE accounts
SET balance = balance - 1000
WHERE id = 1;

UPDATE accounts
SET balance = balance + 1000
WHERE id = 2;

COMMIT;
```

If something goes wrong, we can execute:
```SQL
ROLLBACK;
```

This cancels the uncommitted changes.
Important SQL Transaction Commands

|Command|	Purpose|
|--|--|
|BEGIN|	Starts a transaction.|
|COMMIT|	Permanently saves changes.|
|ROLLBACK|	Cancels uncommitted changes.|
|SAVEPOINT|	Creates a point to which we can roll back.|

ACID Properties
SQL transactions follow four important properties called ACID.

|Property|	Meaning|
|---| ---|
|Atomicity|	All operations succeed or none succeed.|
|Consistency|	Database remains in a valid state.|
|Isolation|	Concurrent transactions do not improperly interfere with each other.|
|Durability|	Committed changes are preserved.|

### What are atomic transactions?
Django provides transaction.atomic() to execute multiple database operations as a single transaction.

If all operations succeed, changes are committed.

If an exception occurs, changes are rolled back.
Example
```python
from django.db import transaction

with transaction.atomic():
    account_a.balance -= 1000
    account_a.save()

    account_b.balance += 1000
    account_b.save()

```
If an exception occurs inside the atomic block, both database changes are rolled back.
Why do we use Atomic Transactions?
- To maintain database consistency.
- To prevent partial updates.
- To ensure multiple operations succeed or fail together.
- To handle critical operations like money transfers and order processing.
SQL Transaction vs Django Atomic Transaction

|SQL Transaction|	Django Atomic Transaction|
|-- |--|
|Uses SQL commands.	|Uses Python code.||
|BEGIN, COMMIT, ROLLBACK.	|transaction.atomic().|
|Managed directly through SQL/database interface.	|Managed through Django's database transaction API.|
|Database-level concept.	|Django implementation of database transactions.|

Important: Django ORM operations executed inside transaction.atomic() participate in the same transaction when they use the same database connection.