# Stack
This project is built on the following stack (from front to back):
* Bootstrap, Chart.JS, and jQuery
* Daphne (web server)
* Django
* PostgreSQL

## Bootstrap, Chart.JS, jQuery
Bootstrap is a very popular front-end framework built on top of jQuery and vanilla HTML/CSS/JavaScript. It makes styling elements and managing layout much easier. Documentation is available at https://getbootstrap.com/docs/5.0/getting-started/introduction/

## Daphne
Daphne is a production web server that we chose to use because of its ability to integrate with Django Channels, a websocket server that we intended to use to update the maps on the web app pages. We were unable to get Channels to work, but kept Daphne as our web server to make a future Channels integration easier to implement. Documentation is available at https://channels.readthedocs.io/en/stable/

## Django
Django is a data-oriented backend that runs on Python. We chose it because this web app is data-driven, and Django works well with data-driven apps. Also, most IE's are familiar with Python (ourselves included), so it had a short learning curve compared to other backends. Documentation is available at https://docs.djangoproject.com/en/3.2/

## PostgreSQL
PostgreSQL (informally known as Postgres) is our database software. It stores data from the Quuppa Positioning Engine (QPE) that's been processed by the filtering algorithm (running as a system service: rtls-udptransfer.service)