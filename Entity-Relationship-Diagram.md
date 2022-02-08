## How to auto-generate an Entity Relationship Diagram of the 121 Platform Database

1. Use the library [SchemaSpy](https://github.com/schemaspy/schemaspy)
2. Follow instructions on [installing prerequisites](https://schemaspy.readthedocs.io/en/latest/installation.html)
3. Download the executable `schemaspy-6.1.0.jar` itself from https://github.com/schemaspy/schemaspy/releases/tag/v6.1.0
4. Download Postgres driver `postgresql-jdbc-42.3.2.jar` from https://jdbc.postgresql.org/download.html#supported
5. Go to directory where `schemaspy-6.1.0.jar` is located
6. Assuming that you have a server (host) running the 121 Platform with a database accessible from outside (i.e. not in a Docker container):
7. Generate the documentation by running: `java -jar schemaspy-6.1.0.jar -t pgsql11 -db <databasename> -host <hostname> -port <portnumber> -s "121-service" -u <username> -pfp -dp postgresql-42.3.2.jar -o "outputdir"` (replace the items between < > with your actual values)
8. In the output folder, open index.html in your browser
9. You can inspect all tables and their relationships under 'Relationships' tab. You can also click any table under 'Tables' and see all its relationships with other tables.
10. To make the ERD - instead of on test-vm - on your local database or any other database, change the database credentials accordingly.