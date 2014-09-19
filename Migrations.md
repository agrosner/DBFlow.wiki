# DB Migrations made easy!

Whenever you modify the DB schema you need to increment the DB version through the ``DBConfiguration``. Also you need to add a ```Migration``` to the configuration or define the migration via ```/assets/migrations/{versionName.sql}```. 

Here is an example of adding a column to the DB: 

