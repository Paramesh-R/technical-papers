# AMA Questions - Dec 25, 2026

### 1. Which method is used to modify an existing record in Django?
  **Method 1:**
- Use ```get()``` to retrieve the existing record.
- Modify the field values
- ```save()``` updates the record in the database

**Method 2:**
- QuerySet's update() method: Student.objects.filter(id=1).update(name="John")


### 2. Where is the database configuration defined in Django?
Database configuration is defined in settings.py inside the Django project.

### 3. What is use of Django?
Django is a Python web framework used to develop web applications quickly and securely.

Some Built-in features:
- Database Management
- Authentication
- Admin Panel
- URL Routing
- Security
- Templates
- REST APIs


### 4. What are the features of Django ORM?
Django ORM acts as a bridge between Python code and the database, making database operations easier without manually writing SQL queries.


### 5. What are the different field types in Django?
- Text Fields
- Numeric Fields
- Date and Time Fields
- Boolean Fields
- File Fields
  
### 6. What is the difference between forms.Form and forms.ModelForm?
**forms.Form**
- Fields must be defined manually.
- Not directly connected to a database model.
- We handle saving data to the database manually.

**forms.ModelForm**
- Fields are automatically generated from a Django model.
- Directly connected to a database model.
- Provides a built-in save() method to save data.
- 
### 7. What is the difference between PUT and POST methods?
- POST → Create a new record.
- PUT → Completely update/replace an existing record.
- PATCH → Partially update an existing record.
### 8. What is the command used to run a Django project?
```python manage.py runserver```
### 9. What do we write in urls.py?
we write URL patterns (routes) in urls.py to connect URLs with their corresponding views.
### 10. What is a model in Django?
A Model in Django is a Python class that represents a database table.

Each attribute (field) in the model represents a column in that table.
### 11. What is namespacing in Django?
Namespacing in Django is a way to uniquely identify URL names when multiple applications have URLs with the same name.

It helps avoid URL naming conflicts between different apps.
### 12. What is Django Template Language (DTL)?
Django Template Language (DTL) is Django's built-in template language used to generate dynamic HTML pages by inserting Python data into HTML templates.
|Syntax	|Purpose|
|---|---|
|{{ }}	|Display variables|
|{% %}	|Execute template tags|
|{{ value\|filter }}	|Apply filters|
|{# #}	|Add comments|
### 13. In which port the django will run by default?
Django runs on port 8000 by default.

Default URL: http://127.0.0.1:8000/

To run on a different port:
```python manage.py runserver 8080```