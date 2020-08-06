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

# Solver API

# Run API

# Result API