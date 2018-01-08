Faktory tries to be as simple to manage as possible.  The most important element to understand is that Faktory has a notion of "environment", which is `development` by default.  If you deploy Faktory, you should change this to `production`, which activates automatic backups and a few other differences in behavior.

## In Production

Faktory stores its data in `/var/lib/faktory/db`.

Faktory will automatically back up its data store hourly and keep 24 backups.  Note the backups share datafiles so 24 backups does not mean 24 copies of the same data.  Backups reside in /var/lib/faktory/db/{shared,meta,private}.
If you want to back up with a different frequency, you can set `FAKTORY_BACKUP_FREQUENCY` to a time duration, e.g. FAKTORY_BACKUP_FREQUENCY=10m will back up every 10 minutes.  The system will still keep 24 backups so you'll have 4 hours of backups.

You can restore the latest backup using `faktory-cli restore`.  Faktory must be shut down before restoring.

The FLUSH command, which clears all job data out of Faktory, will log a warning when used.

## In Development

Faktory stores its data in `~/.faktory/db`.

Automatic backups are disabled.  Manual backups are still possible with `faktory-cli backup`.

The FLUSH command will not log a warning.  It is designed to be used during test suite runs to clear existing state so it is normal and expected during development.