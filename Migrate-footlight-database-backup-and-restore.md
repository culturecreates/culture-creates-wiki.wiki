# Migrate footlight database backup and restore

1. Clone [Footlight-aggregator ](https://github.com/culturecreates/footlight-aggregator).
2. Find the script [database-restore-script.sh](https://github.com/culturecreates/footlight-aggregator/blob/main/script/database-restore-script.sh)
3. #Run the script: `sh database-restore-script.sh -s <source_server_ip_address> -d <dump_file_location> -l <pem_file_path> -a <destination_ip_address> -p <destination_port>`

Example: `script % sh database-restore-script.sh -s 3.96.80.223 -d /home/footlight/database-backups/2023_05_25_11_00_AM-dump/ -l /culture-creates/server-access.pem -a 127.0.0.1 -p 27017`