# Steps to restore dump

* With credentials    
`mongorestore --host "$DESTINATION_IP" --port "$DESTINATION_PORT" --username "$DATABASE_USER_NAME" --password "$DATABASE_PASSWORD" --db footlight-calendar ./database-backup/footlight-calendar --drop`
* Without credentials    
`mongorestore --host "$DESTINATION_IP" --port "$DESTINATION_PORT" --db footlight-calendar <dump-file> --drop`

# Example for MondoDB running in Docker 
1. cd into your footlight-calendar-api directory

`docker-compose up`

2. cd into the directory containing the dump file directory "footlight-calendar"

`docker cp ./footlight-calendar footlight_db:/`

3. open a terminal in container running MongoDB

`mongorestore --db footlight-calendar ./footlight-calendar`