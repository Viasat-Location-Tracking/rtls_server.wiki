This project is built on the following stack (from front to back):
* Bootstrap, Chart.JS, and jQuery
* Daphne (web server)
* Django
  * Whitenoise
  * Channels (ish, see below)
* PostgreSQL

# Bootstrap, Chart.JS, and jQuery
## Bootstrap
Bootstrap is a very popular front-end framework built on top of jQuery and vanilla HTML/CSS/JavaScript. It makes styling elements and managing layout much easier. Documentation is available at https://getbootstrap.com/docs/5.0/getting-started/introduction/

## Chart.JS
Chart.JS is a JavaScript plugin that makes it very easy to make beautiful graphs. This is how the map works. It's just a scatter plot with the floor plan inserted as a background image using CSS. Documentation is available at https://www.chartjs.org/docs/latest/

## jQuery
jQuery is incredible useful when selecting HTML elements (DOM elements) (`$("#foo")`), as well as for AJAX functions (`$.ajax({...});`), event handlers (`$("#foo").click(doSomething);`), and a lot more. I believe Bootstrap is dependent on jQuery as well. Documentation is available at https://api.jquery.com/

# Daphne
Daphne is a production web server that we chose to use because of its ability to integrate with Django Channels, a websocket server that we intended to use to update the maps on the web app pages. We were unable to get Channels to work, but kept Daphne as our web server to make a future Channels integration easier to implement. Documentation is available at https://channels.readthedocs.io/en/stable/

# Django
Django is a data-oriented backend that runs on Python. We chose it because this web app is data-driven, and Django works well with data-driven apps. Also, most IE's are familiar with Python (ourselves included), so it had a short learning curve compared to other backends. Documentation is available at https://docs.djangoproject.com/en/3.2/

## Django middleware: Whitenoise
Daphne, for some reason, does not serve static files (like images, etc.). It only seems to serve Django views and websocket connections. In production mode, Django doesn't either (it expects your production web server to do that). Rather than configure an entire second web server - like apache or nginx - just to serve the static files, we added the Whitenoise Django middleware so that Django itself would serve static files. Documentation is available at http://whitenoise.evans.io/en/stable/django.html

## Django app: Channels
Channels brings websocket support to Django. As mentioned above, we intended to use Channels to drive the map views so that we could update them in near-real-time. However, Channels proved too complex for us to implement in the span of our senior project. It requires its own special Redis database (the docs instruct you to spin up a Redis server with Docker). Channels could be an area for future senior project teams to further improve the map display. Documentation is available at https://channels.readthedocs.io/en/stable/

# PostgreSQL
PostgreSQL (informally known as Postgres) is our database software. It stores data from the Quuppa Positioning Engine (QPE) that's been processed by the filtering algorithm (running as a system service: rtls-udptransfer.service). Documentation is available at https://www.postgresql.org/docs/current/