Faktory Enterprise allows the developer to declare a set of jobs to perform as a group and fire a callback when all of those jobs are complete or successful. This is known as a batch of jobs. Batches can be nested into robust complex workflows that implement your complex business processes.

## Batch Commands

All batch commands have the form `BATCH [subcommand]`.

## Declaring a Batch and Callback

Use the BATCH NEW command to create a batch with a JSON blob that represents either/both a success or complete callback job. Each batch has a unique BID to identify it.

```
bid = BATCH NEW {"description":"An optional description for the Web UI",
             "success":{"jobtype":"MySuccessCallback","args":[user_id],"queue":"critical"},
             "complete":...}
  jid = BATCH PUSH ...
  jid = BATCH PUSH ...
BATCH COMMIT
```

Although this simple example doesn't show it, you may nest batches arbitrarily deep. The initial batch data has a TTL of 30 minutes and will expire if your code does not call BATCH COMMIT. Each job you push will have the Batch BID placed into its "custom" data hash.

## Reopening a Batch

You can dynamically add more jobs or nested, child batches to a batch by reopening it:

```
BATCH OPEN bid
  jid = BATCH PUSH ...
  childbid = BATCH NEW ...
    childjid = BATCH PUSH ...
  BATCH COMMIT childbid
BATCH COMMIT bid
```

Note that, once committed, only a job within the batch may reopen it.  Faktory will return an error if you dynamically add jobs from "outside" the batch; this is to prevent a race condition between existing batch jobs finishing and the outsider adding more jobs.

## Callbacks

The initial batch creation must include a success and/or a complete job callback.  A callback is job that Faktory will enqueue once the batch of jobs has completed or succeeded. You can specify `args`, `queue`, etc and a callback can fail and retry like any other job.

```
{"jobtype":"MySuccessCallback","args":[user_id],"queue":"critical"}
```

## Status

You can retrieve the status of a batch using the BATCH STATUS command. This returns a JSON blob of data associated with the batch:

```
BATCH STATUS bid
{"bid":<bid>,"total":17,"pending":14,"failed":3","created_at":"2019-11-18T13:48:25Z","description":"..."}
```

## Web UI

The Faktory Enterprise Web UI includes a Batches tab where you can get a list of currently defined batches and their status.