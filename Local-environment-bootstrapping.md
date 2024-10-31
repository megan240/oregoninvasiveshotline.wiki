This page describes the steps required to ensure that a local development
environment is populated with "managed" (as opposed to user-generated) data.

Prepare containers
------------------

If not already available, you might need to build the image defined by
`docker/Dockerfile` (used by all of the application containers)::

  docker compose build

Due to the advancing age of the codebase, you will likely need to
disable a check that is present in `docker/Docker`::

  RUN PIPENV_CUSTOM_VENV_NAME=${APP_ENV} pipenv check

Simply comment out this line be prepending a '#'::

  #RUN PIPENV_CUSTOM_VENV_NAME=${APP_ENV} pipenv check

Prepare database
----------------

- Ensure that the database container is created/initialized. If you
  have already initialized it, you can simply move/remove the path::

    ${VOLUME_PATH}/postgres/11/main

  where `${VOLUME_PATH}` should be defined in your working path within
  the file `.env` (the repository contains a default version of this
  file `.env-default` which you may copy to the path `.env` and use).

  Once you move or remove this path, ensure the container is started::

    docker compose up -d postgres && docker compose logs -f postgres

  This image will reinitialize your local database with its file-backed
  storage on the path `${VOLUME_PATH}/postgres/11/main`.

- Run the bootstrap container in order to ensure that the application
  is created and up-to-date::

    docker compose up -d bootstrap && docker compose logs -f bootstrap

  The output should look something akin to::

    bootstrap-1  | Docker secret 'SentryDSN' is unavailable.
    bootstrap-1  | The backend 'emcee.backends.docker' does not support SMTP configuration.
    bootstrap-1  | Docker secret 'GOOGLE_API_KEY' is unavailable.
    bootstrap-1  | Operations to perform:
    bootstrap-1  |   Apply all migrations: admin, auth, comments, contenttypes, counties, flatpages, images, notifications, reports, sessions, sites, species, users
    bootstrap-1  | Running migrations:
    bootstrap-1  |   Applying users.0001_initial... OK
    bootstrap-1  |   Applying contenttypes.0001_initial... OK
    bootstrap-1  |   Applying admin.0001_initial... OK
    bootstrap-1  |   Applying admin.0002_logentry_remove_auto_add... OK
    bootstrap-1  |   Applying admin.0003_logentry_add_action_flag_choices... OK
    bootstrap-1  |   Applying contenttypes.0002_remove_content_type_name... OK
    bootstrap-1  |   Applying auth.0001_initial... OK
    bootstrap-1  |   Applying auth.0002_alter_permission_name_max_length... OK
    bootstrap-1  |   Applying auth.0003_alter_user_email_max_length... OK
    bootstrap-1  |   Applying auth.0004_alter_user_username_opts... OK
    bootstrap-1  |   Applying auth.0005_alter_user_last_login_null... OK
    bootstrap-1  |   Applying auth.0006_require_contenttypes_0002... OK
    bootstrap-1  |   Applying auth.0007_alter_validators_add_error_messages... OK
    bootstrap-1  |   Applying auth.0008_alter_user_username_max_length... OK
    bootstrap-1  |   Applying auth.0009_alter_user_last_name_max_length... OK
    bootstrap-1  |   Applying auth.0010_alter_group_name_max_length... OK
    bootstrap-1  |   Applying auth.0011_update_proxy_permissions... OK
    bootstrap-1  |   Applying auth.0012_alter_user_first_name_max_length... OK
    bootstrap-1  |   Applying species.0001_initial... OK
    bootstrap-1  |   Applying reports.0001_initial... OK
    bootstrap-1  |   Applying comments.0001_initial... OK
    bootstrap-1  |   Applying comments.0002_auto_20150813_0849... OK
    bootstrap-1  |   Applying comments.0003_change_default_visibility... OK
    bootstrap-1  |   Applying counties.0001_initial... OK
    bootstrap-1  |   Applying counties.0002_auto_20150804_1609... OK
    bootstrap-1  |   Applying counties.0003_add_default_ordering_to_county_model... OK
    bootstrap-1  |   Applying sites.0001_initial... OK
    bootstrap-1  |   Applying flatpages.0001_initial... OK
    bootstrap-1  |   Applying images.0001_initial... OK
    bootstrap-1  |   Applying images.0002_auto_20150727_1511... OK
    bootstrap-1  |   Applying users.0002_auto_20150730_1458... OK
    bootstrap-1  |   Applying reports.0002_report_county... OK
    bootstrap-1  |   Applying notifications.0001_initial... OK
    bootstrap-1  |   Applying reports.0003_auto_20150806_1715... OK
    bootstrap-1  |   Applying reports.0004_auto_20150821_1027... OK
    bootstrap-1  |   Applying reports.0005_auto_20150826_1632... OK
    bootstrap-1  |   Applying reports.0006_auto_20151013_1331... OK
    bootstrap-1  |   Applying reports.0007_change_default_ordering... OK
    bootstrap-1  |   Applying sessions.0001_initial... OK
    bootstrap-1  |   Applying sites.0002_alter_domain_unique... OK
    bootstrap-1  |   Applying species.0002_auto_20150707_1614... OK
    bootstrap-1  |   Applying species.0003_auto_20150727_1511... OK
    bootstrap-1  |   Applying species.0004_auto_20150728_0903... OK
    bootstrap-1  |   Applying species.0005_auto_20150730_1319... OK
    bootstrap-1  |   Applying species.0006_auto_20150821_1027... OK
    bootstrap-1  |   Applying species.0007_auto_20160120_1420... OK
    bootstrap-1  |   Applying species.0008_update_help_text... OK
    bootstrap-1  |   Applying users.0003_auto_20150819_0822... OK
    bootstrap-1  |   Applying users.0004_user_phone... OK
    bootstrap-1  |   Applying users.0005_user_has_completed_ofpd... OK
    bootstrap-1  |   Applying users.0006_auto_20151013_1331... OK
    bootstrap-1  |   Applying users.0007_fix_default_ordering_of_user_model... OK
    bootstrap-1  |   Applying users.0008_make_first_and_last_name_nullable... OK
    bootstrap-1  | Docker secret 'SentryDSN' is unavailable.
    bootstrap-1  | The backend 'emcee.backends.docker' does not support SMTP configuration.
    bootstrap-1  | Docker secret 'GOOGLE_API_KEY' is unavailable.
    bootstrap-1  | 
    bootstrap-1  | 0 static files copied to '/static', 213 unmodified.

Install data fixtures
---------------------

- The `species` fixture appears to be out-of-date. Edit the fixture::

    oregoninvasiveshotline/species/fixtures/species.json

  by replacing all occurences of::

    "category": 5,

  with::

    "category": 13,

- Ensure all containers are running::

    docker compose up -d ; docker compose ps
    
- Launch a shell in the application container::

    docker compose exec app /bin/bash

  and run the following commands to load fixture data::

    /opt/venv/bin/python manage.py loaddata dummy_user
    /opt/venv/bin/python manage.py loaddata counties
    /opt/venv/bin/python manage.py loaddata pages
    /opt/venv/bin/python manage.py loaddata category
    /opt/venv/bin/python manage.py loaddata severity
    /opt/venv/bin/python manage.py loaddata species

Further notes
-------------

At this point, you should have a fully-functional local environment.

There will be one user created, as noted in the README::

  username/email: foobar@example.com
  password:       foobar

Other than users and reports, all of the schema and tables should be
populated as they would be in production.

You can populate this environment with reports by simply running
through the report workflow `/reports/create` and attaching arbitrary
images you might have lying around.

To programmatically generate data, you can review the tests shipped
with the application, e.g., `oregoninvasiveshotline/reports/tests.py`.

As an example::

  docker compose exec app /bin/bash
  /opt/venv/bin/python manage.py shell
  >>> import random
  >>> from django.contrib.gis.geos import Point
  >>> from oregoninvasiveshotline.reports.models import *
  >>> from oregoninvasiveshotline.species.models import *
  >>>
  >>> users = User.objects.order_by('?')
  >>> categories = Category.objects.order_by('?')
  >>> species = Species.objects.order_by('?')
  >>> for i in range(10):
  ...    point = Point(
  ...        -122 - random.randrange(0,100,1) * 0.01,
  ...        45 + random.randrange(0,100,1) * 0.01
  ...    )
  ...    county = None
  ...    if County.objects.filter(the_geom__intersects=point).exists():
  ...        county = County.objects.get(the_geom__intersects=point)
  ...    Report.objects.create(
  ...        point=point,
  ...        county=county,
  ...        created_by=users[random.randrange(1, users.count(), 1) - 1],
  ...        reported_category=categories[random.randrange(1, categories.count(), 1) - 1],
  ...        reported_species=species[random.randrange(1, species.count(), 1) - 1]
  ...    )