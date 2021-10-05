- Ensure that you have Python 3.6 or higher.
- Ensure that you have the CouchDB server installed and running.
  - Create the database `publications` in the CouchDB server using its interface.
  - Ensure that the database is given read/write access for the CouchDB server account to be used.
  - Record the CouchDB server account name and password for the `settings.yaml` file below.

- Install the required Python modules (see `requirements.txt`)
  - tornado
  - CouchDB2 (since version 5.1)
  - pyyaml
  - requests
  - XlsxWriter

- Edit your settings file, specifying the CouchDB connection, site name, etc.
  A template file [`settings_template.yaml`](/pekrau/Publications/blob/master/publications/settings_template.yaml) is available.

- Run the following scripts to initialize the database and to create the first account.

      $ python scripts/init_database.py
      $ python scripts/create_admin.py

- Set up the tornado web server to start on boot, using the port number you have defined
  in the settings file.

- Set a proxy from your outward-facing web server (Apache, nginx, or
  whatever your site supports) for the tornado server.
