# Possible problems

## Error `database is locked` while running `autosubmit expid`

If the error appears when creating a new experiment, then the culprit is `/esarchive/autosubmit/ecearth.db`. 

To fix it, follow these instructions:

`cd /esarchive/autosubmit/`

`sqlite3 ecearth.db .dump > ecearth.db.dump`

`mv ecearth.db ecearth.db~`

`cat ecearth.db.dump | sqlite3 ecearth.db`

`chmod 777 ecearth.db`

Finally, you can delete the old database `ecearth.db~`.

## Error `database is locked` while running `autosubmit create`

In this case, the most probable cause of this issue is that the `/esarchive/autosubmit/%expid%/pkl/job_packages_%expid%.db` database has been blocked by a process. The user should stop any autosubmit run currently using that experiment and then try again. If that doesn't free the database, then delete the file and execute `autosubmit create` again.

Also, it could happen that the job historical db ( where the experiment stats are located) is locked. In that case, an `autosubmit dbfix <expid>` can solve it. 


## Fixing errors with the job_list.pkl after /esarchive space issues 

Sometimes, when the space of the disk is full, some issues may arise when you try to recover the experiment

to resolve them, introduce the following commands:

```shell
rm /esarchive/autosubmit/$YOUR_EXPID/pkl/job_list_*
autosubmit create $YOUR_EXPID -np
autosubmit recovery $YOUR_EXPID --all -s # if you have to recover the previous workflow status
``` 

Note: In future versions, these steps will be more automatic



