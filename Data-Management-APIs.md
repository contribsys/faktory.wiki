It's inevitable: you will have cases where you enqueue bad data or have jobs which need pruning, migration or some other rare use case.  For this, Faktory provides low-level data management APIs so you can script certain repairs or migrations.

> Please be warned: MUTATE commands can be slow and/or resource intensive. **They should not be used as part of your application logic.**

## MUTATE

The MUTATE command takes a single JSON hash with three parts:

1. A target structure, legal values are "retry", "scheduled", "dead".
2. A filter to match jobs within that structure by JIDs, regexp or exact jobtype, e.g., `*uid:12345*`
3. An command to perform on matching jobs: "kill", "discard" or "requeue"

### Examples

Find all scheduled jobs with type `QuickbooksSyncJob` and discard them:

```
MUTATE {"cmd":"discard","target":"scheduled","filter":{"jobtype":"QuickbooksSyncJob"}}
```

Clear the Retry queue completely:

```
MUTATE {"cmd":"discard","target":"retry","filter":{"regexp":"*"}}
```

Send a specific JID in the Retry queue to the Dead queue:

```
MUTATE {"cmd":"kill","target":"retry","filter":{"jids":["123456789"]}}
```

Enqueue all retries with a first argument matching "bob":

```
MUTATE {"cmd":"requeue","target":"retry","filter":{"regexp":"*\"args\":[\"bob\"*"}}
```

Note the regexp filter scans the entire job payload and can be tricky to get right, for instance you'll probably need * on both sides.  Proceed with caution: MUTATE can be a sharp knife. The `regexp` filter option is passed to Redis's `SCAN` command directly, read the [SCAN documentation](https://redis.io/commands/scan) for further details.

## Client Implementation

Please see Faktory's [Go client package](https://github.com/contribsys/faktory/blob/master/client/admin.go) for one example of how worker libraries can implement MUTATE.

## Notes

* MUTATE is best effort; it makes no attempt to lock or make its actions atomic. Since job data is constantly changing, race conditions will be possible and even common.
* At the moment Queues cannot be mutated, only sets like Scheduled, Retries, and Dead.