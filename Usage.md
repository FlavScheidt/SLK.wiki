In order to collect the data about the consumption of resources of your queries, you must execute SLK indicating where you queries are. SLK will then call HADOOP to perform seven executions of your queries. The data will be collected on runtime and then stored for further analises.

Note that SLK never collects any data without beeing called.

# Video Demonstration

You can find a video demonstration of the usage of SLK [here](https://www.youtube.com/watch?v=jakaQwm5GpM&feature=youtu.be).

# Step by Step

## The Data

Load your data to your Hadoop enviroment as usual.

## The Queries

At the config file, you had been required to provide a path to a directory where the queries you want to execute will be. Move the queries to this directory.

As an example, whe modified the config file as follows:

    #!/bin/bash

    #Complete path to the directory where the queries you want to execute are
    #Be sure to have all of your data on the HDFS
    QUERY_PATH="/home/hadoop/tpch/tpch"

    #Is hadoop operating on a distributed way? (Y/N)
    HADOOP_DISTRIBUTED="Y"

    #Postgree Configuration
    #Please, create database and user for postgreSQL
    DB_NAME="salaak"
    DB_USER="salaak"
    DB_PASS="salaak"

    #Web server configuration
    WEB_HOME="/home/user/SLK/src/www"

So, our queries will be at the directory indicated by the path /home/hadoop/tpch/tpch/.

## Execution

To execute your queries just type at your terminal go to the SLK folder and just type:

    ./bin/slk.sh

## Analyzing

To analyse the data about the resources comsumption, you must go to the SLK's web interface.
More information about the web interface can found at the right side menu.