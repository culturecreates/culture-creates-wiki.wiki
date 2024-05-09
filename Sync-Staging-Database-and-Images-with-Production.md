# <a name="_2pv21hozs8bh"></a>**Overview**
This GitHub Action automates the process of synchronizing the production and staging databases, copying the production database to the staging environment. Additionally, it facilitates the transfer of images from the production Amazon S3 bucket to the staging Amazon S3 bucket.

# <a name="_q97kh2a8k9gf"></a>**Workflow Steps:**
1. **Backup Production Database to Amazon S3**: The action initiates by creating a backup of the production database and storing it securely on Amazon S3.

   **Technical Steps:**

        1.The file name for the new production dump is set as the current date.

        2.SSH into the production instance in Lightsail.

        3.Docker exec into the MongoDB container and create a MongoDB dump using the mongodump command.

        4.Copy the dump file from the container into the instance.

        5.ZIP the dump file and upload into S3.

        6.Remove the dump from the instance as well as the docker container.


2. **Download Backup and Update Staging Database:** Next, the workflow downloads the database backup from Amazon S3 and updates the staging database with the latest production data.

   **Technical Steps:**

        1.SSH into staging instance in Lightsail
    
        2.Download the dump file from S3.
    
        3.UnZIP the file.
    
        4.Copy the file into the MongoDB docker container.
    
        5.Docker exec into the MongoDB container and restore the database with the dump using the mongorestore command.
    
        6.Remove the dump from the instance as well as the docker container.

3. **Copy Support Admins to Staging Database:** The workflow then copies support admins to the staging database, ensuring that the staging environment mirrors the production environment for testing.

   **Technical Steps:**

        1.SSH into the staging environment.
    
        2.Run add-dev-users.py python script to add 4 users for roles Admin, Contributor, Editor and Guest for all calendars. (All users have the same Password)
    
            a.Get all calendars from the database.
        
            b.Create MongoDB documents for the 4 users and make them have access to all the calendars.
        
            c.Save the documents in the users collection.
        

4. **Sync Images from Production to Staging:** Finally, the action synchronizes images from the production S3 bucket to the staging S3 bucket, facilitating consistency across environments.


# <a name="_q97kh2a8k9gf"></a>**Workflow Diagram**
![image](https://github.com/culturecreates/culture-creates-wiki/assets/132546883/8cfe6fbe-2696-46ec-ba15-fdd76bdba946)
