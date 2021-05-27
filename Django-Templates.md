Django uses the "Jinja2" templating system out of the box. There are two main advantages to using templates:
1. Template inheritance, and 
2. Context variable injection

**Note:** This page barely scratches the surface of Jinja templating in Django. If you want to learn more, you can find the documentation at https://docs.djangoproject.com/en/3.2/topics/templates/

# Template Inheritance

We have a basic structure set up for the web app under `/webapp/templates/webapp/` (the reason for the second `webapp` folder is explained in the [Django documentation](https://docs.djangoproject.com/en/3.2/intro/tutorial03/#write-views-that-actually-do-something).) There is a `base.html` file, as well as an HTML file for each tab in the web app. At the top of each template (aside from `base.html`), you'll see the following line:

    {% extends 'base.html' %}

It's important that it's the very first line in the file, otherwise Django will throw an error. This line tells Jinja that we want the current template to be a child template of `base.html`. The base template has `{% block %}` tags in it, which we can override in the current (child) template. Here's what the base template looks like:

#### `base.html`

    <!DOCTYPE html>
    {% load static %}
    <html>
        <head>
            {% block head %}
            <!-- Bootstrap CSS -->
            <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0-beta3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-eOJMYsd53ii+scO/bJGFsiCZc+5NDVN2yr8+0RDqr0Ql0h+rP48ckxlpbzKgwra6" crossorigin="anonymous">
            <title>{% block title %}Quuppa RTLS{% endblock title %}</title>
            <link rel="icon" type="image/png" href="{% static 'webapp/favicon.ico' %}" />
            {% endblock head %}
        </head>
        <body>
            <div class="container">
                {% block navbar %}
                ...
                {% endblock navbar %}
                {% block content %}
                <p>Hello world! This is the base template. Override the 'content' block to put something more interesting here.</p>
                {% endblock content %}
            </div>
            ...
            {% block scripts %}
    
            <!-- Chart.JS -->
            <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
            {% endblock scripts %}
        </body>
    </html>

Looking at the base template, there are several blocks: `title`, `content`, and `scripts`, to name a few. If we want to override one of these blocks in our child template (replacing the content from the base template with our own), we can simply write something like:

    {% extends 'base.html' %}
    {% block content %}

    <h1>Testing, testing, 1, 2, 3</h1>

    {% endblock content %}

Now, when we `render()` this child template in our `views.py`, Django will return the *entire contents of `base.html`*, except the `content` block will be replaced with the stuff from the child template. This saves us from having to type repetitive portions of our HTML templates, and allows us to focus only on the actual content of each child page. Neat. The final rendered HTML that's returned to the client will look something like this:

    <!DOCTYPE html>
    {% load static %}
    <html>
        <head>
            {% block head %}
            <!-- Bootstrap CSS -->
            <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.0.0-beta3/dist/css/bootstrap.min.css" rel="stylesheet" integrity="sha384-eOJMYsd53ii+scO/bJGFsiCZc+5NDVN2yr8+0RDqr0Ql0h+rP48ckxlpbzKgwra6" crossorigin="anonymous">
            <title>{% block title %}Quuppa RTLS{% endblock title %}</title>
            <link rel="icon" type="image/png" href="{% static 'webapp/favicon.ico' %}" />
            {% endblock head %}
        </head>
        <body>
            <div class="container">
                {% block navbar %}
                ...
                {% endblock navbar %}
                {% block content %}

                <h1>Testing, testing, 1, 2, 3</h1>

                {% endblock content %}
            </div>
            ...
            {% block scripts %}
    
            <!-- Chart.JS -->
            <script src="https://cdn.jsdelivr.net/npm/chart.js"></script>
            {% endblock scripts %}
        </body>
    </html>

# Context Variable Injection
In `views.py`, when we call `render()`, we can pass a `context` variable as the third argument. This allows us to pass dynamic values to Jinja to be included in our webpage. For instance, if we build our context variable (using database data, Python functions, hard-coded values, etc.) to look like this:

#### In `views.py`

    context = {
        "workstation_name": "Workstation 1A",
        "time": "11:25 PM",
        "day_of_week": "Wednesday",
        "date": "May 26, 2020"
    }

then we can include those variables in an HTML template file like this:
#### In a child template 

    {% extends 'base.html' %}
    {% block content %}
    
    <h1>{{ workstation_name }}</h1>
    <p>The current time is {{ time }} on {{ day_of_week }}, {{ date }}</p>
    
    {% endblock content %}

That `<p>` tag, for instance, would then render out to include our context variables like so:

    <p>The current time is 11:25 PM on Wednesday, May 26, 2020</p>

## Loops
We can also do some REALLY cool stuff with loops. Let's say our context variable looks like this:

#### In `views.py`

    context = {
        "workstations" : [
            "Workstation 1A" : {
                "status": "online",
                "time_online": "34 minutes",
                "problems": "none"
            },
            "Workstation 1B" : {
                "status": "online",
                "time_online": "56 minutes",
                "problems": "jammed conveyor"
            },
            "Workstation 2" : {
                "status": "offline",
                "time_online": "N/A",
                "problems": "none"
            }
        ]
    }

If we want to make a table describing the state of each of our workstations, we could do something like this in a template file:

#### In a child template

    {% extends 'base.html' %}
    {% block content %}
    
    <table>
        <thead>
            <tr>
                <th>Workstation Name</th>
                <th>Status</th>
                <th>Time Online</th>
                <th>Problems</th>
            </tr>
        </thead>
        <tbody>
            {% for workstation in workstations %}
            <tr>
                <td>{{ workstation.name }}</td>
                <td>{{ workstation.status }}</td>
                <td>{{ workstation.time_online }}</td>
                <td>{{ workstation.problems }}</td>
            </tr>
            {% endfor %}
        </tbody>
    </table>
    
    {% endblock content %}

This would generate a new table row with the corresponding values for each workstation in the `workstations` context variable.