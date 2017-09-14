- Install the required software:
  - Python 2.7
  - tornado
  - CouchDB
  - pyyaml
  - requests

- Edit your settings file, specifying the CouchDB connection, site name, etc.
  A template file [settings.yaml](/pekrau/Publications/blob/master/publications/settings.yaml) is available for copying or editing.

- Create the database `publications` in the CouchDB system using its
  interface.

- Run the following scripts to initialize the database and to create the first account.

      $ python scripts/init_database.py
      $ python scripts/create_admin.py

- Set up the tornado web server to start on boot, using the port number you have defined
  in the settings file.

- Set a proxy from your outward-facing web server (Apache, nginx, or
  whatever your site supports) for the tornado server.
