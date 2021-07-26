# Overview
In this guide, we will demonstrate how to deploy AIFlow with Airflow as the scheduler and MySQL as the database.

The image below shows the components of an AIFlow deployment. AIFlow Server is the main component, which is responsible for submitting workflows to the scheduler, manage the life cycle of the workflows, and bookkeeping the metadata of the AIFlow projects. Notification service is used to handle event sending and event listening during scheduling and running the workflows. The scheduler should support event-based scheduling and is responsible for scheduling the workflow. All the components above need a database, and we use MySQL as the database.

[[/images/AIFlow-Deploy-Overview.png|AIFlow Deployment Overview]]

# Install AIFlow
Before we start deploying the components, you need to install the AIFlow with the command.
```
pip install aiflow
```
or you can install the aiflow from source.

# Database setup
Before we start deploying AIFlow, let's creat the database we are going to use. In this guide, we will create one database for each components. You can create the database with the following command:
```
CREATE DATABASE airflow CHARACTER SET UTF8mb3 COLLATE utf8_general_ci;
CREATE DATABASE aiflow CHARACTER SET UTF8mb3 COLLATE utf8_general_ci;
CREATE DATABASE notification CHARACTER SET UTF8mb3 COLLATE utf8_general_ci;
```

# Notification Service

To start the notification service, you can run the start_notification_service.py script.

```
usage: start_notification_service.py [-h] [--port PORT]
                                     [--database-conn DATABASE_CONN]
                                     [--enable-ha ENABLE_HA]
                                     [--server-uris SERVER_URIS]

optional arguments:
  -h, --help            show this help message and exit
  --port PORT           The port on which to run notification service， default is 50052
  --database-conn DATABASE_CONN
                        Database connection info
  --enable-ha ENABLE_HA
                        Whether to start a notification service with HA
                        enabled, default is false
  --server-uris SERVER_URIS
                        When HA is enabled, multiple server URIs must be set
                        with comma separated
```

- Start a notification service with default port
`start_notification_service.py --database-conn=${MYSQL_CONN}`

- Start notification service with ha enabled
`start_notification_service.py --database-conn=${MYSQL_CONN} --enable-ha=true --server_uris=${URIs}`

If you see "Notification master started.", the notification service is successfully started.

# Airflow As Scheduler
We use Airflow, which is enhanced with an event based scheduler, as our scheduler.

1. Set environment variable
```
export AIRFLOW_HOME=/airflow/home
export MYSQL_CONN=mysql://username:password@database/table
```

2. Prepare the Airflow Configuration.
Running the following script will create a airflow.cfg at the $AIRFLOW_HOME directory that it is configured to use the event based scheduler.
```
cd ${AIRFLOW_HOME}

airflow db init
mv airflow.cfg airflow.cfg.tmpl
awk "{gsub(\"sql_alchemy_conn = sqlite:///${AIRFLOW_HOME}/airflow.db\", \"sql_alchemy_conn = ${MYSQL_CONN}\"); \
    gsub(\"load_examples = True\", \"load_examples = False\"); \
    gsub(\"load_default_connections = True\", \"load_default_connections = False\"); \
    gsub(\"dag_dir_list_interval = 300\", \"dag_dir_list_interval = 3\"); \
    gsub(\"executor = SequentialExecutor\", \"executor = LocalExecutor\"); \
    gsub(\"dags_are_paused_at_creation = True\", \"dags_are_paused_at_creation = False\"); \
    gsub(\"# mp_start_method =\", \"mp_start_method = forkserver\"); \
    gsub(\"# scheduler =\", \"scheduler = EventBasedSchedulerJob\"); \
    gsub(\"execute_tasks_new_python_interpreter = False\", \"execute_tasks_new_python_interpreter = True\"); \
    gsub(\"min_serialized_dag_update_interval = 30\", \"min_serialized_dag_update_interval = 0\"); \
    print \$0}" airflow.cfg.tmpl > airflow.cfg
```

3. Prepare database
```
airflow db reset -y
```

4. Create Admin user
```
# create a default Admin user for airflow
airflow users create \
    --username admin \
    --password admin \
    --firstname admin \
    --lastname admin \
    --role Admin \
    --email admin@example.org
```

5. Start airflow scheduler
```
AIRFLOW_DEPLOY_PATH="${AIRFLOW_HOME}/airflow_deploy"
airflow event_scheduler --subdir=${AIRFLOW_DEPLOY_PATH} --server-uri ${NOTIFICATION_SERVICE_URI}
```
Note that the default server-uri is localhost:50052, you may need to set the server-uri to match the notifcation service we started.

6. Start airflow webserver
```
airflow webserver
```
After the webserver started, you should see the log print out the port it is listening on. And you should be after to log in with the Admin user.

# AIFlow Server
AIFlow server and the airflow scheduler should run on the same machine, as they rely on the filesystem to submit workflow.

## Configuration

To start an AIFlow server, you need to prepare a configuration file, `master.yaml`. AIFLow will look for the `master.yaml` in the $AIRFLOW_HOME directory or $HOME/airflow directory if $AIRFLOW_HOME is not set. Therefore, you should have the `master.yaml` in the right place. And the configuration file we will be using is the following.

```
# Config of master server

# endpoint of master
server_ip: localhost
server_port: 50051
# uri of database backend for AIFlow
db_uri: mysql://username:password@database/table
# type of database backend in master, can be SQL_LITE, MYSQL, MONGODB
db_type: MYSQL

# High avaliability is disable by default
#enable_ha: false
# 
#ha_ttl_ms: 10000

# whether to start the default notification service, default is True
start_default_notification: False
# uri of the notification service. Use the server_ip: server_port if not set.
notification_uri: localhost:50052

# whether to start the meta data service, default is True
#start_meta_service: True

# whether to start the model center service, default is True
#start_model_center_service: True

# whether to start the metric service, default is True
#start_metric_service: True

# whether to start the scheduler service, default is True
#start_scheduler_service: True

# scheduler config
scheduler:
  scheduler_class_name: ai_flow_plugins.scheduler_plugins.airflow.airflow_scheduler.AirFlowScheduler
  scheduler_config:
    # AirFlow dag file deployment directory, i.e., where the airflow dag will be.
    airflow_deploy_path: /airflow_deploy
    # Notification service uri used by the scheduler service.
    notification_service_uri: localhost:50052
```

Note:
- You need to specify the database connection string
- We start the notification service in the previous section so we set start_default_notification to false. And the notification_uri must match the notification service we started.
- airflow_deploy_path in scheduler config must match the airflow_deploy_path when we start the airflow event based scheduler.

## Start the aiflow server
You can start the aiflow server with the following command.
```
start_aiflow.py
```
And you should see "AIFlow server started".