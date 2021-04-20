The Song database provides all of the song information of Arcaea. Before using the song database you should deploy the service first.

There are double ways to load song data in your song database.

## Using Release
You could [download](../releases) database to `DATABASE_PATH` then override.

## Using songlist
Copy the songlist file to `DATABASE_PATH` and restart the service, then the script will auto-detect and update the database. This operation will not erase your original data, only compare and update fields as needed. 

Using the release version of the song database for first-time deploying is recommended.   
You could append your own song alias in the database.