# Overview
This guide will show you how to install AIFlow.

# Prerequisites
1. python3.7
2. pip
3. MySQL

We strongly recommend using [virtualenv](https://virtualenv.pypa.io/en/latest/index.html) or other similar tools for an isolated Python environment in case of dependencies conflict error, e.g.

```shell
python3 -m venv /path/to/new/virtual/environment
source /path/to/new/virtual/environment/bin/activate
```

Please refer to MySQL  [document](https://dev.mysql.com/doc/refman/8.0/en/installing.html) to install MySQL server and client if needed.

# Install AIFlow
## Install From PyPI

Installing AIFlow from PyPI is as simple as running the following command

```
pip install aiflow
```

## Install From Source
To install AIFlow from source code, you need to have yarn (1.22.10 or newer) to compile the frontend of Airflow. Please refer to [Yarn Installation](https://classic.yarnpkg.com/en/docs/install) on how to install yarn. 

You could run the following commands at the root directory of the source code to install AIFlow:

```shell
cd flink-ai-extended
sh flink-ai-flow/bin/install_aiflow.sh
```
Note: depends on your local environment, you may occur `mysql_config not found` error if you did not install MySQL, 
please refer to the [Troubleshooting](#troubleshooting) section to solve it.

Some shell scripts like start-aiflow.sh will be installed with upon commands.
You could run with `which start-aiflow.sh` to check if the scripts are installed successfully. 

For any other problems during the installation, please refer to the [Troubleshooting](#troubleshooting) section to see if it can help.

# Troubleshooting
## OSError: mysql_config not found
 If you are getting this error when installing AI Flow, you may have problems with mysqlclient installation. Please refer to mysqlclient's [document](https://github.com/PyMySQL/mysqlclient#install) to install mysqlclient properly.