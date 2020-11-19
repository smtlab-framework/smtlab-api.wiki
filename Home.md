Welcome to the homepage for the SMTLab API. This wiki documents the API endpoints and data formats used.

All endpoints return JSON-encoded data. Where a request body is expected, the body must also be JSON-encoded.

# Benchmark API

## Benchmark List: `/benchmarks`

### GET

Returns a list of all benchmarks. Each benchmark is an object with the following fields:

* `id` - the unique identifier of this benchmark
* `name` - the human-readable name of the benchmark

### POST

Creates a new benchmark. The request body must be an object with the following fields:

* `name` - the human-readable name of the benchmark

## Benchmark Details: `/benchmarks/<id>`

`id` must be a valid benchmark ID.

### GET

As benchmark list, but only returns a single object corresponding to the selected benchmark.

### POST

Adds instances to the chosen benchmark. The request body must be a list of objects with the following fields:

* `name` - the human-readable name of the instance
* `body` - the body of the instance, as ASCII text

## Benchmark Runs API: `/benchmarks/<id>/runs`

`id` must be a valid benchmark ID.

### GET

Returns all runs of this benchmark. The response is a list of run objects with the following fields:

* `id` - the unique identifier of the run
* `benchmark_id` - the ID of the corresponding benchmark
* `solver_id` - the ID of the corresponding solver
* `arguments` - the command-line arguments to pass to the solver, expressed as a JSON array of strings
* `performance` - Boolean flag: if true, this is a "performance" run, if false, this is a "regression" run. Used as a scheduler hint

## Benchmark Instance List API: `/benchmarks/<id>/instances`

`id` must be a valid benchmark ID.

### GET

Returns all instances in this benchmark. The response is a list of instance objects with the following fields:

* `id` - the unique identifier of the instance
* `name` - the human-readable name of the instance

## Benchmark Instance Linking API: `/benchmarks/<id>/instances/link`

`id` must be a valid benchmark ID.

### POST

Links existing instances to the selected benchmark. The request body must be a list of instance IDs.

## Instance API: `/instances/<id>`

`id` must be a valid instance ID.

### GET

Returns an instance object with the following fields:

* `id` - the unique identifier of the instance
* `name` - the human-readable name of the instance
* `body` - the body of the instance, as ASCII text

# Solver API

## Solver List API: `/solvers`

### GET

Returns a list of solver objects with the following fields:

* `id` - the unique identifier of the solver
* `name` - the human-readable name of the solver
* `validation_solver` - Boolean flag. If true, this solver is used for validation and ground truth of instances.
* `default_arguments` - string, default arguments this solver is called with during a run, or for validation. JSON array of strings

### POST

Uploads a new solver. The request body must be an object with the following fields:

* `name` - string, the human-readable name of the solver
* `validation_solver` - boolean, marks whether this solver is used for validation and ground truth of instances
* `base64_binary` - string, the Base64-encoded binary of the solver
* `default_arguments` - string, optional, default arguments this solver is called with during a run, or for validation. JSON array of strings

## Solver API: `/solvers/<id>`

`id` must be a valid solver ID.

### GET

Returns a solver object with the following fields:

* `id` - int, the unique identifier of the solver
* `name` - string, the human-readable name of the solver
* `validation_solver` - boolean, marks whether this solver is used for validation and ground truth of instances
* `base64_binary` - string, the Base64-encoded binary of the solver
* `default_arguments` - string, optional, default arguments this solver is called with during a run, or for validation. JSON array of strings

## Solver Run API: `/solvers/<id>/runs`

`id` must be a valid solver ID.

### GET

Returns a list of run objects corresponding to all runs of this solver.

# Run API

## Run List API: `/runs`

### GET

Returns a list of run objects corresponding to all runs of this solver.

### POST

Schedules a new run to be started immediately. The request body must be an object with the following fields:

* `benchmark_id` - ID of the benchmark to be run
* `solver_id` - ID of the solver to be used
* `performance` - Boolean. Set to false to schedule as a regression, or true to schedule as a performance test.
* `arguments` - string, optional. Command-line arguments to pass to the solver. If this parameter is not specified, the solver's default arguments are used. JSON array of strings
* `description` - string, optional. Human-readable description of the run. 

## Run API: `/runs/<id>`

`id` must be a valid run ID.

### GET

Returns a single run object corresponding to the selected run ID.

### POST

Issues control commands to change how a run is scheduled. The request body must be an object with the following fields:

* `action` - string. Specifies the command to issue (see below).

The following actions are available:

* `"reschedule"` - reschedules the specified run. This command is useful for testing a setup if a run is started but not finished, and messages in the queue were lost or not processed correctly.

# Result API

## Run Summary API: `/runs/<id>/summary`

### GET

Returns an object that summarizes the results of a run. The summary object has the following fields:

* `id`: int. Unique ID of this run
* `results`: int. Number of results posted for this run
* `total_time`: int. Total time, in milliseconds, spent by the solver.
* `total_time_minus_timeouts`: int. As total time but computed excluding "timeout" results.
* `sat`: int. Number of "sat" results.
* `unsat`: int. Number of "unsat" results.
* `timeout`: int. Number of "timeout" results.
* `unknown`: int. Number of "unknown" results.
* `error`: int. Number of "error" results.

## Run Result API: `/runs/<id>/results`

### GET

Returns a list of all available results for this run. Each entry in the list is an object with the following fields:

* `id`: int, unique ID of this result
* `run_id`: int, unique ID of the associated run
* `instance_id`: int, unique ID of the associated instance
* `result`: string, must be one of the following: `"no_result"`, `"sat"`, `"unsat"`, `"timeout"`, `"unknown"`, `"error"`
* `runtime`: int, wall time of the solver in milliseconds

### POST

Publishes multiple results for the given run. The request body must be a list of result objects with the following fields (as above):
* `instance_id`
* `result`
* `stdout`: string, standard output from the solver
* `runtime`

Returns a list of result objects with assigned IDs on success.

## Result Detail API: `/results/<id>`

### GET

Returns an object with the following fields:

* `id`: int, unique ID of this result
* `run_id`: int, unique ID of the associated run
* `instance_id`: int, unique ID of the associated instance
* `result`: string, must be one of the following: `"no_result"`, `"sat"`, `"unsat"`, `"timeout"`, `"unknown"`, `"error"`
* `runtime`: int, wall time of the solver in milliseconds
* `stdout`: string, standard output from the solver

## Result Validation API: `/results/<id>/validation`

### GET

Returns a list of validation results for the given result. Each entry in the list is an object with the following fields:

* `id`: the unique ID of this validation result
* `result_id`: ID of the result corresponding to this validation result
* `solver_id`: ID of the solver that was used to validate this result
* `validation`: string, must be one of the following: `"no_result"`, `"valid"`, `"invalid"`, `"timeout"`, `"unknown"`, `"error"`
* `stdout`: string, standard output from the solver

### POST

Publishes multiple validation results for the given result. The request body must be a list of objects with the following fields (as above):
* `solver_id`
* `validation`
* `stdout`

Returns a list of validation result objects with assigned IDs on success.

# Scheduler Messages

Scheduler processes receive messages on the "scheduler" queue.

## Schedule run

This message is an object with the following fields:

* `action` - string, `"schedule"`
* `id` - ID of a run to be scheduled.

## Schedule instances

This message is an object with the following fields:

* `action` - string, `"schedule_instances"`
* `run_id` - ID of a run to be scheduled.
* `instance_ids` - list of IDs of instances to be started.

## Process results

This message is an object with the following fields:

* `action` - string, `"process_results"`
* `run_id` - int, ID of the run corresponding to these results
* `results` - list of result objects, each of which has the following fields:
  * `instance_id` - int, ID of the instance corresponding to this result
  * `result` - string, must be one of the following: `"sat"`, `"unsat"`, `"timeout"`, `"unknown"`, `"error"`
  * `stdout` - string, text corresponding to standard output of the solver. This should include the model if `result = "sat"`.
  * `runtime` - int, wall time of the instance in milliseconds

# Worker Messages

Workers receive messages on the "performance" and "regression" queues. Both queues function identically. The difference between them is that the scheduler can choose to send runs to either queue based on a user hint. For example, worker processes reading the "performance" queue could be set up on a dedicated cluster of identical hardware, whereas "regression" worker processes could be set up on heterogeneous systems where the performance does not need to be closely controlled.

## Run instances

This message is an object with the following fields:

* `action` - `"run"`
* `run_id` - ID of the run (for publishing results)
* `solver_id` - ID of the solver to run
* `instance_id` - ID of the instance to run
* `arguments` - command-line arguments to the solver

## Validate result

This message is an object with the following fields:

* `action` - `"validate"`
* `result_id` - ID of the result
* `solver_id` - ID of the validation solver to use