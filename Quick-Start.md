# Quickstart
The Quickstart will show you how to install AI Flow and help you get started with an example in AI Flow.

- [Prerequisites](#prerequisites)
- [Get Started](#get-started)
  * [Install AI Flow](#install-ai-flow)
  * [Start Servers](#start-servers)
  * [Run Example](#run-example)
  * [Stop Servers](#stop-servers)
- [Work with Docker](#work-with-docker)
  * [Build Image](#build-image)
  * [Start Servers In Docker](#start-servers-in-docker)
  * [Run Example In Docker](#run-example-in-docker)
- [Troubleshooting](#troubleshooting)

## Prerequisites
1. python3.7
2. pip
3. MySQL
4. yarn (1.22.10 or newer)

We strongly recommend using [virtualenv](https://virtualenv.pypa.io/en/latest/index.html) or other similar tools for a isolated Python environment in case of dependencies conflict error, e.g.

```shell
python3 -m venv /path/to/new/virtual/environment
source /path/to/new/virtual/environment/bin/activate
```

You need a started MySQL server. Please refer to MySQL  [document](https://dev.mysql.com/doc/refman/8.0/en/installing.html) to install mysql server and client if needed.
Once MySQL service started, you could create a database for AI Flow to store meta data.
```text
# If your MySQL server version is 8.0+, please remind to create database with specific character set 
# in case of primary key length error when creating Apache Airflow tables, like this:
CREATE DATABASE airflow CHARACTER SET UTF8mb3 COLLATE utf8_general_ci;
```

## Get Started
### Install AI Flow

#### Install From PyPI

```shell
pip install ai-flow
```

#### Install From Source
You can install ai-flow from source code with following commands:

```shell
cd flink-ai-extended
sh flink-ai-flow/bin/install_aiflow.sh
```
Some shell scripts like `start-all-aiflow-service.sh` will be installed with upon commands.
You could run with `which start-all-aiflow-service.sh` to check if the scripts are installed successfully. 

Note: depends on local environment, you may occur `mysql_config not found` errors if you did not installed mysql ever, 
please refer to the [Troubleshooting](#troubleshooting) section to solve it.

### Start Servers
As you may know AI Flow contains three long running services, Notification service, AI Flow Server and Scheduler service(Apache Airflow by default), you could start all services with a single scripts `start-all-aiflow-service.sh` as below. 

The mysql database that you prepared during [Prerequisites](#prerequisites) should be passed as parameter to store metadata scheduler.

```shell
start-all-aiflow-service.sh mysql://user:password@ip_or_hostname/airflow
```

It will take a few minutes the first time you start. Once finished you will get the output like:

```text
~/airflow/airflow.cfg does not exist creating one.
DB: mysql://airflow:***@host.docker.internal/airflow
Initialization done
Try to create admin airflow user
Admin user admin created
Starting AIFlow Server
AIFlow Server started
...
Airflow deploy path: /root/aiflow/airflow_deploy
Visit http://127.0.0.1:8080/ to access the airflow web server.
Visit http://127.0.0.1:8080/ to access the airflow web server.
```
You can see the login page when visit http://127.0.0.1:8080/ and you can login with the default user name(admin) and password(admin).
This is the scheduler web UI which you can see the workflows that you submitted.

### Run Example

We have prepared a simple workflow to get started, you could follow several steps to run it.

```shell
# The example is prepared in ${SOURCE_CODE_DIR}/examples/demo, ${SOURCE_CODE_DIR} is the absolute path 
# of the flink-ai-flow source code (e.g. /tmp). Now you can submit the workflow to AI Flow Server.
SOURCE_CODE_DIR=/tmp/flink-ai-extended/flink-ai-flow
python ${SOURCE_CODE_DIR}/examples/demo/workflows/simple_workflow/simple_workflow.py
```

You can find the scheduled workflow on the [Airflow Web Server](http://127.0.0.1:8080/).

The outputs of each job can be found under `${AIRFLOW_HOME}/logs/demo.simple_workflow`.

### Stop Servers

Run following command to stop notification server, Airflow Server and AI Flow Server:

```shell
start-all-aiflow-services.sh
```
## Work with Docker

### Build Image
Currently we have not publish an image to Docker Hub, but a Dockerfile is provided, which helps users start the servers and submit workflows. You can build an image from source with following commands:
```shell
cd flink-ai-extended/flink-ai-flow
docker build --rm -t ai-flow:v1 .
```

### Start Servers In Docker
Now you have an image named ai-flow with tag v1. You can start all servers by running the image.
The mysql database that you created during [Prerequisites](#prerequisites-1) need to be passed, e.g.
```shell
docker run -it -p 8080:8080 ai-flow:v1 mysql://user:password@ip_or_hostname/airflow
```
Note, the `ip_or_hostname` should be replaced with `host.docker.internal`(if your MySQL server is started in host machine) or any valid IP address which can be accessed in docker.

### Run Example In Docker
To submit a workflow, you can run following commands in docker command line.
```shell
python ${FLINK_AI_FLOW_SOURCES}/examples/demo/workflows/simple_workflow/simple_workflow.py
```
You can find the scheduled workflow on the [Airflow Web Server](http://127.0.0.1:8080/).
Once the workflow is done, you can check its correctness by viewing the output logs under `${AIRFLOW_HOME}/logs/demo.simple_workflow/` directory or via [Web UI](http://127.0.0.1:8080/). 


## Troubleshooting
### 1. OSError: mysql_config not found
If your are getting this error when installing AI Flow, you may have problem on mysqlclient installation.
Please refer to mysqlclient's [document](https://github.com/PyMySQL/mysqlclient#install) to install mysqlclient properly.

### 2. Can't connect to MySQL server in docker
Detail message: `(2002, "Can't connect to MySQL server on '127.0.0.1' (115)")`

If your MySQL server is started at your local machine, your need to replace `mysql://user:password@127.0.0.1/airflow` with `mysql://user:password@host.docker.internal/airflow`.

### 3. caching_sha2_password could not be loaded

Due to MySQL's [document](https://dev.mysql.com/doc/refman/8.0/en/upgrading-from-previous-series.html), caching_sha2_password is the the default authentication plugin since MySQL 8.0. If you meet this problem 
when launching docker, you can fix it by changing it back to naive version. To do that, in your MySQL server on host machine, type following command:

```SQL
ALTER USER 'username'@'%' IDENTIFIED WITH mysql_native_password BY 'password';
ALTER USER 'username'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
FLUSH PRIVILEGES; 
```
Then restart MySQL service and the docker image.



