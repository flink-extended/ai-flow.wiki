# Quickstart
The Quickstart will show you how to start AI Flow and help you get started with an example in AI Flow.

- [Running AI Flow locally](#running-ai-flow-locally)
  * [Install AI Flow](#install-ai-flow)
  * [Start Servers](#start-servers)
  * [Run Example](#run-example)
  * [Stop Servers](#stop-servers)
- [Running AI Flow in Docker](#running-ai-flow-in-docker)
  * [Build Image](#build-image)
  * [Start Servers In Docker](#start-servers-in-docker)
  * [Run Example In Docker](#run-example-in-docker)
- [Troubleshooting](#troubleshooting)

## Running AI Flow locally
### Install AI Flow
Please refer to [[Install AIFlow|Install AIFlow]] for the installation guide.

### Start Servers
As described in [[design doc|FlinkAIFlowDesign]],  AI Flow contains three long running services, Notification service, AI Flow Server and Scheduler service(Apache Airflow by default), you could start all services with a single scripts `start-all-aiflow-services.sh` as below. The mysql database that you prepared during [[Installation|Install AIFlow]] should be passed as parameter to store metadata scheduler.

```shell
start-all-aiflow-services.sh mysql://user:password@ip_or_hostname/airflow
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
```
You may have noticed that some logs are related to Apache Airflow, which is the default [[scheduler service|https://github.com/alibaba/flink-ai-extended/wiki/FlinkAIFlowDesign#scheduler-service]]. You can visit the scheduler [[Web UI|http://127.0.0.1:8080]] refer to the output and login with the default user name(admin) and password(admin), then you can see the workflows that you submitted.

### Run Example

We have prepared a [simple workflow](https://github.com/alibaba/flink-ai-extended/tree/master/flink-ai-flow/examples/demo) to get started, you could download it to local machine and try it with following command.

```shell
python demo/workflows/simple_workflow/simple_workflow.py
```

You can find the scheduled workflow on the [Airflow Web Server](http://127.0.0.1:8080/).

The outputs of each job can be found under `${AIRFLOW_HOME}/logs/demo.simple_workflow`.

### Stop Servers

Run following command to stop notification server, Airflow Server and AI Flow Server:

```shell
stop-all-aiflow-services.sh
```
## Running AI Flow in Docker

### Build Image
Currently we have not publish an image to Docker Hub, but a Dockerfile is provided, which helps users start the servers and submit workflows. You can build an image from source with following commands:
```shell
cd flink-ai-extended/flink-ai-flow
docker build --rm -t ai-flow:v1 .
```

### Start Servers In Docker
Now you have an image named ai-flow with tag v1. You can run image with following command.
```shell
docker run -it  -p 8080:8080 ai-flow:v1 /bin/bash
```
After that you can start servers within container refer to [Start Servers](#start-servers).

### Run Example In Docker
To submit a workflow, you can run following commands in docker command line.
```shell
python /opt/aiflow/examples/demo/workflows/simple_workflow/simple_workflow.py
```
You can find the scheduled workflow on the [Airflow Web Server](http://127.0.0.1:8080/).
Once the workflow is done, you can check its correctness by viewing the output logs under `${AIRFLOW_HOME}/logs/demo.simple_workflow/` directory or via [Web UI](http://127.0.0.1:8080/). 


## Troubleshooting
### 1. Can't connect to MySQL server in docker
Detail message: `(2002, "Can't connect to MySQL server on '127.0.0.1' (115)")`

If your MySQL server is started at your local machine, your need to replace `mysql://user:password@127.0.0.1/airflow` with `mysql://user:password@host.docker.internal/airflow`.

### 2. caching_sha2_password could not be loaded

Due to MySQL's [document](https://dev.mysql.com/doc/refman/8.0/en/upgrading-from-previous-series.html), caching_sha2_password is the the default authentication plugin since MySQL 8.0. If you meet this problem 
when launching docker, you can fix it by changing it back to naive version. To do that, in your MySQL server on host machine, type following command:

```SQL
ALTER USER 'username'@'%' IDENTIFIED WITH mysql_native_password BY 'password';
ALTER USER 'username'@'localhost' IDENTIFIED WITH mysql_native_password BY 'password';
FLUSH PRIVILEGES; 
```
Then restart MySQL service and the docker image.

### 3. pytz.exceptions.UnknownTimeZoneError: 'Can not find any timezone configuration'

The `UnknownTimeZoneError` is a common problem in Ubuntu when starting the airflow, which can refer to [pytz.exceptions.UnknownTimeZoneError: 'Can not find any timezone configuration'](https://github.com/linuxserver/docker-headphones/issues/43). The solution is to set the locale environment variable `TZ` correctly, e.g.

```
export TZ=America/Indiana/Indianapolis
```

