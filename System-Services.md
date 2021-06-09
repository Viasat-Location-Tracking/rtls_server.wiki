Some components of the project are set up as system services. This is so that they will launch automatically when the server is booted, and will automatically restart if they crash for any reason. They are supervised by a process called `systemd`, which handles many such services in Ubuntu. Services are created and defined using `.service` files, located under `/etc/systemd/system/`. Documentation for systemd (which is probably not necessary to work on this project, but is provided for reference) is available at https://www.freedesktop.org/wiki/Software/systemd/

The basic commands needed to work with system services are:
Task | Command
---- | --------
Start a service | `sudo systemctl start <service name>`
Stop a service | `sudo systemctl stop <service name>`
Restart a service | `sudo systemctl restart <service name>`
See the status of a service | `systemctl status <service name>` (note `sudo` is optional)
Update `systemd` with new changes made to `.service` files | `sudo systemctl daemon-reload`

# Services In This Project
At the time of writing, there are two pieces of this project that are set up as system services:

## Daphne server (rtls-daphne)
**Service file location:** `/etc/system/system/rtls-daphne.service`

Daphne runs as a system service since we always want the production web server to be running. (If Daphne goes down, any attempted connections to quuppartls.ime.calpoly.edu will time out.)

**Note:** In our experience, it seems that if you change HTML template files, the changes will be reflected in the browser as soon as you save them and reload the page. However, for Python changes to take effect, you must restart Daphne using `sudo systemctl restart rtls-daphne`. I don't know why this is, but it seems to be the way it works.

## UDP-to-Postgres transfer service (rtls-udptransfer)
**Service file location:** `/etc/systemd/system/rtls-udptransfer.service`

This is a Python script that reads in filtered data from the Quuppa UDP stream, performs some edge zone/track decision making, and writes it to the `webapp_datapoint` table in the Postgres database. We want this to run all the time, since if it stops running, no new data enters the database, and the web app will stop working correctly.