Django models describe objects in your project. Ultimately, they end up describing database tables to be created in your database engine (Postgres, in our case). Models are defined in `models.py`, at the app level. You can find more documentation about Django models at https://docs.djangoproject.com/en/3.2/topics/db/models/ 

This project has three models in it at the time of writing: `DataPoint`, `ClinicItem`, and `Tag`. Admittedly, our table structure is rather sloppy, and could probably benefit from some time spent sitting down and designing a good, robust data structure with proper foreign keys and such. We were in a rush. Cut us some slack.

We initially wanted to create `models.ForeignKey` relationships between the different tables to make it easier to run queries (and also because that's how you're supposed to describe related tables in relational databases), but we realized that because of the cascading deletion that comes with foreign keys, if we were to reassign a tag to a new piece of WIP, we would lose all of the historical data attached to that tag. Rather than spend time designing the proper way to set up the models/database tables, we just did away with foreign keys entirely and matched everything by manually comparing `tag_id` fields.

The overall design of our models looks like this. This could definitely be improved upon:

Model | Role
----- | ----
`DataPoint` | Describe an incoming data point from the filtering algorithm
`ClinicItem` | Track which tags are currently in the clinic
`Tag` | Track which tag ID (MAC address) corresponds to which piece of WIP (identified by serial number). 

Our `webapp/models.py` looks like this:

    from django.db import models
    from django.contrib.postgres.fields import ArrayField

    # Create your models here.
    class DataPoint(models.Model):
        tag_id = models.CharField(max_length=150)
        timestamp = models.DateTimeField()
        zone = ArrayField(models.CharField(max_length=150, null=True))
        x_pos = models.DecimalField(decimal_places=2, max_digits=4)
        y_pos = models.DecimalField(decimal_places=2, max_digits=4)
        button_pushed = models.BooleanField()

        def __str__(self):
            return "Tag %s at %s" % (self.tag_id, self.timestamp)

    class Tag(models.Model):
        tag_id = models.CharField(max_length=50)
        tag_name = models.CharField(max_length=150)
        serial_num = models.CharField(max_length=150)
        valid_after = models.DateTimeField()
        valid_before = models.DateTimeField(null=True)

        def __str__(self):
            return "Tag %s, serial number %s" % (self.tag_id, self.serial_num)

    class ClinicItem(models.Model):
        tag_id = models.CharField(max_length=150)
        serial_num = models.CharField(max_length=150)
        added_to_clinic = models.DateTimeField()
        removed_from_clinic = models.DateTimeField(null=True)
        from_zone = ArrayField(models.CharField(max_length=150))
        problem = models.CharField(max_length=1000)

        def __str__(self):
            return "Tag %s, serial number %s" % (self.tag_id, self.serial_num)

We create a class for each object we want to describe, and extend the `models.Model` class. Each variable inside the class represents an attribute of that object, which will ultimately correspond to a column in the database table for that model. For instance, in the `DataPoint` model, we have `tag_id`, `timestamp`, `zone`, `x_pos`, `y_pos`, and `button_pushed` variables which describe attributes of each data point as it comes in from the filtering algorithm (rtls-udptransfer.service). The syntax is relatively straightforward and self-explanatory.