1 . Enable the plugin
Add the datastore plugin to your CKAN config file:

    ckan.plugins = datastore

2 . Set-up the database
The DataStore requires a separate PostgreSQL database to save the DataStore resources to.
List existing databases:

    psql -l

3 . Create users and databases
(Tip) - f your CKAN database and DataStore databases are on different servers, then you need to create a new database user on the server where the DataStore database will be created. As in Installing CKAN from source we’ll name the database user ckan_default:

       createuser -S -D -R -P -l ckan_default

Create a database_user called datastore_default. This user will be given read-only access to your DataStore database in the Set Permissions step below:

     createuser -S -D -R -P -l datastore_default

Create the database (owned by ckan_default), which we’ll call datastore_default:

      createdb -O ckan_default datastore_default -E utf-8

4 . Set URLs
Now, uncomment the ckan.datastore.write_url and ckan.datastore.read_url lines in your CKAN config file which is development.ini (line 49 & 50 ) and edit them if necessary, for example:

     ckan.datastore.write_url = postgresql://ckan_default:pass@localhost/datastore_default
     ckan.datastore.read_url = postgresql://datastore_default:pass@localhost/datastore_default

Replace pass with the passwords you created for your ckan_default and datastore_default database users.