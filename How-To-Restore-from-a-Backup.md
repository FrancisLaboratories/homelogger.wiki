You may restore from a backup by following this procedure. You will need your backup zip file handy.

1. Make sure HomeLogger is not running.
1. Unzip the contents of your zip file to a new folder (e.g. `homelogger-backup-restore` or something like that)
2. Find the homelogger `data` folder. If you cloned from GitHub it will be at `server/data`. If you are using Docker, it will be wherever you specified in your `docker-compose.yml` file. You can create it if it doesn't exist
3. If there is already stuff in the `data` folder, make a back up copy of it (just in case).
4. Replace the entire contents of the `data` folder with the contents of your `homelogger-backup-restore` folder. 
5. Under the `data/db` folder, rename the `homelogger-backup-xxxxxxxxx.db` file to `homelogger.db`.
6. You may now start HomeLogger. While starting, make sure to monitor the console output for any errors. 

If you run into any issues with this process, please create a new discussion post in the [Get Help](https://github.com/FrancisLaboratories/homelogger/discussions/categories/get-help) section of this repo. 

Please make sure to follow the [Contributer Guidelines](https://github.com/FrancisLaboratories/homelogger/blob/main/CONTRIBUTORS.md) when creating discussion posts, PRs, and Issues, or otherwise interacting with the repo.