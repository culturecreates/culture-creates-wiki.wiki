# Steps to restore dump to Postgres database:
1. Run the command 
*With credentials </br>
`mongorestore --host "$DESTINATION_IP" --port "$DESTINATION_PORT" --username "$DATABASE_USER_NAME" --password "$DATABASE_PASSWORD" --db footlight-calendar ./database-backup/footlight-calendar --drop`
* Without credentials</br>
`mongorestore --host "$DESTINATION_IP" --port "$DESTINATION_PORT" --db footlight-calendar <dump-file> --drop`
