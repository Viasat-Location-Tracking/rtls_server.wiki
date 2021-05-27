The intricacies of Django are beyond the scope of this wiki, but the basic flow of an HTTP request through the system is described below. More documentation is available at https://docs.djangoproject.com/en/3.2/intro/overview/

The basic flow of a client request (either HTTP or Websocket) through the system looks like this:

[[images/http_request_flow.png]]

## HTTP Requests
### Step 1: Daphne and the Project-Level `urls.py`
Essentially, for an HTTP request, Daphne forwards the request to Django, which compares the requested URL against the project-level `urls.py`. At the time of writing, the `/admin` path is sent over to the built-in Django Admin app (which is very useful for doing quick-and-dirty diagnostics on the Postgres database), and everything else is sent to the app-level `urls.py` within the `webapp` app (which houses the project). Before sending the request along, Django strips whatever portion of the URL was matched in the project-level `urls.py`. In our case, since we are matching against an empty string, all requests aside from `/admin` are forwarded to the app-level `urls.py`, and nothing is stripped.

### Step 2: The App-Level `urls.py`
Inside the app-level `urls.py`, Django compares the remaining portion of the URL (in this case, the whole thing) against a list of possible matches. Each possible URL corresponds to a view defined in `views.py`.

#### `webapp/urls.py`

    from django.urls import path

    from . import views

    urlpatterns = [
        path('', views.index, name='index'),
        path('mainline', views.mainline, name='mainline'),
        path('clinic', views.clinic, name='clinic'),
        path('manager', views.manager, name='manager'),
        path('executive', views.executive, name='executive'),
        path('ie', views.ie, name='ie'),
        path('tagAssign', views.tagAssign, name = 'tagAssign'),
        path('insert_tagAssign', views.insert_tagAssign, name = 'insert_tagAssign'),
        path('data', views.data, name='data'), # used for returning metrics and other data via AJAX requests on the browser side
        path('updateClinicTable', views.update_clinic_table, name='updateClinicTable')
    ]

#### `webapp/views.py`

    from django.http import HttpResponse, HttpRequest, JsonResponse, HttpResponseBadRequest, HttpResponseRedirect
    from django.shortcuts import render, redirect
    ...
    
    # Mainline Page
    def mainline(request):
        context = {...}
        return render(request, 'webapp/mainline.html', context)
    
    # Homepage
    def index(request):
        return redirect(reverse('webapp:mainline'))
    
    # Clinic Page
    def clinic(request):
        return render(request, 'webapp/clinic.html')
    
    # Manager Page
    def manager(request):
        return render(request, 'webapp/manager.html')
    
    ...

### Step 3: `views.py`
As you can see, each url in `urls.py` maps to a function in `views.py`. This is where we get `views.mainline`, `views.clinic`, etc. Inside those view functions, you can do just about anything you want. The only rule is you have to return some kind of HttpResponse or JsonResponse at the end. These functions are where we do things like query the Postgres database using [Django's super snazzy dynamic model API](https://docs.djangoproject.com/en/3.2/topics/db/queries/), render HTML pages, etc.

Once we have gathered information from the database, processed the data as needed, sent a few emails, launched some carrier pigeons, and whatever else we want to do in our view, it's time to return an HTML page to the client. In order to keep our code DRY and avoid repeating ourselves, we use HTML templates to create our pages. We use Django's `render()` shortcut to return an HttpResponse, passing in the original `HttpRequest` and the path to the template we want to use. We can also pass in a JSON-formatted context variable as the third argument, which will be useful when we are building the template itself. This wraps up the request-response exchange between the client and the server. Django templates are covered in more detail in the [[Django Templates]] page.

## Websocket Requests
### Step 1: `routing.py`
`routing.py` serves a very similar function to Django's `urls.py`. It examines the URL of the incoming websocket connection and determines how to handle it. In this case, instead of sending the connection to a given *view*, Channels sends it to a *consumer*. Consumers handle incoming websocket connections, much the same way as views handle incoming HTTP requests.

#### `routing.py`

    from django.urls import path
    
    from . import consumers
    
    websocket_urlpatterns = [
        path('ws/map/', consumers.MapConsumer.as_asgi())
    ]

This `routing.py` is extremely simple - it takes incoming connections to the `ws/map/` URL and spins up a new instance of a MapConsumer (defined in `consumers.py`) to handle each incoming request. That's it.

### Step 2: `consumers.py`
This is where we define how we want to handle the incoming connection - whether we want to accept it, reject it, ask for authentication, etc. We can do just about anything we want in here, much like in `views.py`. The only requirement is that we call `self.accept()` to accept the connection, or `self.close()` to reject it. We can also do things like `self.send()` to send data back to the client that originated the connection.

#### `consumers.py`

    import json
    from channels.generic.websocket import JsonWebsocketConsumer
    
    class MapConsumer(JsonWebsocketConsumer):
        def connect(self):
            self.accept()
    
        def disconnect(self, close_code):
            pass
        
        def receive(self, json_data):
            self.send(json_data=json_data)

At the moment, nothing really happens beyond accepting incoming requests and echoing back data received from the client. Channels is complicated, and we didn't have time to figure this part out. This consumer could probably be built out to send map data to the client, which would then update the Chart.JS maps appropriately.