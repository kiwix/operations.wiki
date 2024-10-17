Aside from a Zimfarm instance which is not covered in this documentation, WP1 relies on a compute instance (mwcurator) and a Trove DB.

This documentation details the procedure to restore both components.

# Recreate mwcurator cloud VPS instance and database (if necessary)

You may need to request additional quota for these steps if the original machines are still running.

1. Go to https://horizon.wikimedia.org/
2. Select `mwoffliner` as your project (you must be an admin of `mwoffliner`)
3. (Optional) Re-create the application server
   1. Under Compute -> Instances
   1. Select “Launch Instance”
   2. Under “Source” use debian-11-bullseye
   3. Under “Flavor” choose an appropriate number of vCPUs, RAM and disk
4. Re-create the database server
   1. Under Database -> Instances
   1. Select “Launch Instance”
   2. Under “Volume Size”, choose an appropriate number of GB to handle the size of the database (60 GB at the time of writing)
   3. Under “Datastore”, choose `mariadb`
   4. Under “Flavor” choose an appropriate number of vCPUs, RAM and disk (the original database server was `g4.cores2.ram4.disk20 | 4GB RAM`).
   5. Under “Initialize Databases”
      1. Initial Databases: `enwp10_prod`
      2. Initial Admin User: `wp1`
      3. Password: generate a secure password externally and paste in. Write it down, you'll need it later of course.
5. Under “Advanced”
   1. Configuration Group: `wp1-db-import` (will make the db import faster)

# Set up the replacement application server (if necessary)

1. Install docker using [these directions](https://docs.docker.com/engine/install/debian/#install-using-the-repository).

# Import the database from a backup (if necessary)

Follow [these directions](https://github.com/kiwix/operations/wiki/Restore-Wiki-from-a-backup) to access the database borg backups. You will need BitWarden credentials. The name of the backup store is `wp1db`.

*NOTE: This step should be performed on a local machine. The application server will not have enough storage to hold the database backup files.*

Find the hostname of your new Trove (database) instance that you created above. This is in Horizon under Databases -> Instances. Click the instance name and you should see something like this:

![image](https://github.com/user-attachments/assets/17e18ef8-59ee-404d-bbb4-081ddc3cd111)

Set up an SSH tunnel to that database host, through your toolforge account. You can use the command:

```
ssh -L 4711:ofi3zurkdgo.svc.trove.eqiad1.wikimedia.cloud:3306 login.toolforge.org
```

*NOTE: See [the Wikimedia Cloud docs](https://wikitech.wikimedia.org/wiki/Help:Toolforge/Database#Connecting_to_the_database_replicas) for more information on setting up the tunnel. You will need to have Tools or Toolforge credentials set up in your `~/.ssh/config` file for this to work. See [this help file](https://wikitech.wikimedia.org/wiki/SRE/Production_access#Setting_up_your_access) for details on setting up SSH.*

Find your backup file. Mine was in `/data/restore/root/.borgmatic/mysql_databases/tdlqt33y3nt.svc.trove.eqiad1.wikimedia.cloud/` but if the production trove hostname changes, yours could be different.

Use the following command, entering the password you chose above, to start restoring the database:

```bash
mysql -h 127.0.0.1 -P 4711 -u wp1 -p enwp10_prod < data/restore/root/.borgmatic/mysql_databases/tdlqt33y3nt.svc.trove.eqiad1.wikimedia.cloud/enwp10_prod
```

In testing, this took about 7 hours and 7 minutes.