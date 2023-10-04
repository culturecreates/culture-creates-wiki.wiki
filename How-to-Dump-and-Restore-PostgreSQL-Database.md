This process was documented for use in the Capacitor project. 

# Steps to find container_id
1. SSH to the instance from which the dump is to be created.
2. List all docker containers and identify the postgres container id.
    `docker ps`

# Steps to dump a Postgres database:
1. Identify the docker container id from the above steps.
2. Execute the following command:
   `docker exec -t postgres-container-id pg_dumpall -c -U username > dump_`date +%d-%m-%Y"_"%H_%M_%S`.sql`
3. Executing the above command with proper user name and postgres-container-id will create a dump file with an extension ‘.sql’.

# Steps to restore dump to Postgres database:
1. Create a temporary database. Without a database other than the target database we cannot delete the target database.
   `docker exec -it postgres-container-id psql -U user-name -d target-database-name -c "CREATE DATABASE TEMP;"`
2. Drop the target database.
   `docker exec -it postgres-container-id psql -U user-name -d temp -c "DROP DATABASE target-database-name;”`
3. Create a database with the same target-database-name.
   `docker exec -it postgres-container-id psql -U user-name -d temp -c "CREATE DATABASE target-database-name;”`
4. Drop the 'TEMP' database.
   `docker exec -it postgres-container-id psql -U user-name -d target-database-name -c "DROP DATABASE TEMP;”`
5. Restore the dump to the newly created database.
   `docker exec -i postgres-container-id psql -U user-name -d target-database-name < dump-file-name.sql`