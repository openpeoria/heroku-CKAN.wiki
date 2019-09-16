1 . Enable the plugin
Add the datastore plugin to your CKAN config file:

    ckan.plugins = stats text_view image_view recline_view datastore

2 . Set-up the database
The DataStore requires a separate PostgreSQL database to save the DataStore resources to.
List existing databases:

    sudo -u postgres psql -l

 Create users and databases
(Tip) - f your CKAN database and DataStore databases are on different servers, then you need to create a new database user on the server where the DataStore database will be created. As in Installing CKAN from source we’ll name the database user `ckan_default`:

    sudo createuser -U postgres -S -D -R -P -l ckan_default

Create a database user called `datastore_default`. This user will be given read-only access to your DataStore database in the Set Permissions step below:

    sudo createuser -U postgres -S -D -R -P -l datastore_default

Create the database (owned by `ckan_default`), which we’ll call `datastore_default`:

    sudo createdb -U postgres -O ckan_default datastore_default -E utf-8

 Set URLs
Now, uncomment the `ckan.datastore.write_url` and `ckan.datastore.read_url` lines in your CKAN config file which is `development.ini` (line 49 & 50 ) and edit them if necessary, for example:

    ckan.datastore.write_url = postgresql://ckan_default:pass@localhost/datastore_default
    ckan.datastore.read_url = postgresql://datastore_default:pass@localhost/datastore_default

Replace pass with the passwords you created for your `ckan_default` and `datastore_default` database users.

 Set Permissions 

Once the DataStore database and the users are created, the permissions on the DataStore and CKAN database have to be set. CKAN provides a paster command to help you correctly set these permissions.

    paster --plugin=ckan datastore set-permissions -c development.ini | sudo -u postgres psql --set ON_ERROR_STOP=1

provide the path to the config file (`development.ini`)

3 . Test the set-up

The DataStore is now set-up. To test the set-up, (re)start CKAN and run the following command to list all DataStore resources:

    curl -X GET "http://127.0.0.1:5000/api/3/action/datastore_search?resource_id=_table_metadata"

This should return a JSON page without errors.
