- Install the required software:
  - Python 2.7
  - tornado
  - CouchDB
  - pyyaml
  - requests

- Create the database 'publications' in the CouchDB system using its
  interface.

- Edit your settings file, specifying the CouchDB connection, site
  name, etc.

- Run the following scripts to initialize and to create the first account.

      $ python scripts/init_database.py
      $ python scripts/create_admin.py

- Set up the tornado web server to start on boot, using a suitable
  port number.

- Set a proxy from your outward-facing web server (Apache, nginx, or
  whatever your site supports) for the tornado server.
