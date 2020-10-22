# Set up a database

It's possible to use SMTLab with SQLite, but this will likely not scale to larger deployments and this setup cannot be used if you want to run multiple separate API service endpoints.

MariaDB/MySQL is strongly recommended.

The database instance does not need to be publicly accessible, but it must be accessible from all servers hosting the SMTLab API service.

# Set up the message broker

Download [ElasticMQ](https://github.com/softwaremill/elasticmq) and run it. You should not need to create a configuration file or customize any settings.

# Download and configure smtlab-api

Clone the repository for the API service. Create a new virtual environment for it and install all necessary dependencies.

Edit `config.py` as follows:

* Choose a random value for `SECRET_KEY` to replace the default.
* Set `SQLALCHEMY_DATABASE_URI` to an appropriate connection string for your database.
* Set `QUEUE_URL` to an appropriate URL for ElasticMQ.

# Install and run the API server

Run the `install.py` script in the root of the API service directory to set up the database and create an administrative user.

Once this is done, the API server can be run either as a standalone Flask application or under a WSGI server such as gunicorn.

Export the `SMTLAB_USERNAME` and `SMTLAB_PASSWORD` environment variables for your administrative user to use with the CLI.

# Download the CLI scripts

Clone the repository for smtlab-cli. Create a new virtual environment and install all necessary dependencies.

# Create service users for the scheduler and worker

Run the `create_user.py` script to create service users for the other SMTLab services. This needs to be done twice: once for the scheduler and once for the worker.

You can use the `-r / --role` flag to select the correct permissions for the `scheduler` and `worker` roles automatically.

Note the username and password for each of these service users.

# Install and run the scheduler

Clone the smtlab-scheduler repository, create a virtual environment, and install the necessary dependencies.

Edit `config.py` as follows:

* Set `SMTLAB_API_ENDPOINT` to the URL of the API service.
* Set `SMTLAB_USERNAME` and `SMTLAB_PASSWORD` to the username and password for the scheduler service user.
* Set `THREADS` to the number of threads available for the scheduler.

Once this is done, the scheduler can be run by executing `scheduler.py`.

# Install and run the worker

Clone the smtlab-worker repository, create a virtual environment, and install the necessary dependencies.

Edit `config.py` as follows:

* Set `SMTLAB_API_ENDPOINT` to the URL of the API service.
* Set `SMTLAB_USERNAME` and `SMTLAB_PASSWORD` to the username and password for the worker service user.
* Set `THREADS` to the number of threads available for the worker.

Once this is done, the worker can be run by executing `worker.py`.