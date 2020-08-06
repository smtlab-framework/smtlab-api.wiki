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
* `arguments` - the command-line arguments to pass to the solver
* `performance` - Boolean flag: if true, this is a "performance" run, if false, this is a "regression" run. Used as a scheduler hint

## Benchmark Instance List API: `/benchmarks/<id>/instances`

`id` must be a valid benchmark ID.

### GET

Returns all instances in this benchmark. The response is a list of instance objects with the following fields:

* `id` - the unique identifier of the instance
* `name` - the human-readable name of the instance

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
* `default_arguments` - string, default arguments this solver is called with during a run, or for validation

### POST

Uploads a new solver. The request body must be an object with the following fields:

* `name` - string, the human-readable name of the solver
* `validation_solver` - boolean, marks whether this solver is used for validation and ground truth of instances
* `base64_binary` - string, the Base64-encoded binary of the solver
* `default_arguments` - string, optional, default arguments this solver is called with during a run, or for validation

## Solver API: `/solvers/<id>`

`id` must be a valid solver ID.

### GET

Returns a solver object with the following fields:

* `id` - int, the unique identifier of the solver
* `name` - string, the human-readable name of the solver
* `validation_solver` - boolean, marks whether this solver is used for validation and ground truth of instances
* `base64_binary` - string, the Base64-encoded binary of the solver
* `default_arguments` - string, optional, default arguments this solver is called with during a run, or for validation

## Solver Run API: `/solvers/<id>/runs`

`id` must be a valid solver ID.

### GET

Returns a list of run objects corresponding to all runs of this solver.

# Run API

# Result API