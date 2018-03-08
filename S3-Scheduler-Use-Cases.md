## Section 2. Scheduler Use Cases

* ED 2.1: **Simple Job Submission** \
  Flux-ED supports simple job submission requesting only a number of cores,
  via `flux submit` or `flux run`.
  - Implementation: \
  `flux submit --cores=N` or `flux run --cores=N` create a simple jobspec
  with a flat request for a number of cores. That request is signed and
  sent along as job request.

* ED 2.2: **FIFO Scheduler** \
  Flux-ED scheduler will allocate jobs in first-in order.
  - Implementation: \
  TBD

* ED 2.3: **Interactive Jobs** \
  Interactive jobs will be submitted directly to an instance by selecting
  an "interactive" job class (name TDB?). This will be the default for
  `flux run`, with `flux submit` the class may be selected with a cmdline
  option.
  - Implementation: \
  Requested job class is denoted in a jobspec field. The default field
  value will place the job into the normal scheduling queue, but a
  setting of "interactive" (or other suitable name) will place the job
  into a queue that is optimized to reduce to queue wait-time by applying
  other constraints (smaller max core counts, reduced runtime). The scheduler
  may need to hold resources in reserve for interactive queues. The amount
  Needs slightly more design.

* ED 2.4: **Job Feasibility** \
  Jobs submitted that cannot run under the current configuration will
  be rejected during submission with an illustrative error message.
  - Implementation: \
  Job Feasibility checks are completed by a job ingest plugin or set of
  plugins that check various parameters and reject the job if those
  parameters do not satisfy feasibility. The flux error message returned
  to the user should have a space for a detailed reason string or
  message that can be printed by the job submission utility (not just
  an error number)
