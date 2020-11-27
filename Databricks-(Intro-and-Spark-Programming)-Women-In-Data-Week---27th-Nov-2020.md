Holly Smith (from Databricks) presenting.

Background (Roisin McCarthny presenting): longevity of firm lives is falling (lot's of stats on how long firms stick around and how that has been declining in past 50 years). No longer a luxury to keep skills upto data; absolutely essential. Lots of facts and stats about how Covid19 has affected women's employment more than men (on average). Future proofing careers is hard enough when you are on the front foot, rather than on the back foot.

Holly's mission: a more representative group of people solving the world's toughest data problems.

Spark is 10 years old. 100's of thousands of use across the world. Can be accessed via Python and SQL; also R and Scala. We won't touch on all languages, mainly python and SQL.

# Course objectives
0) Intro & Demystify buzzwords
1) identify core features of spark
2) Describe how data frames are created and evaluated in spark
3) apply the dataframe API to process and analyse data
4) Demonstrate how spark is optimised and  executed on a cluster

## 0) Intro and Buzzwords

### Cloud Ecosystem
The story about the Cloud is about Black Friday (not sure if true or urban myth). Black Friday - a big online shopping day pushed demand up for ONE DAY. Rest of the year it sat idle. This let to idea of infrastructure as a service. This is how AWS started offering this service.
Cloud - not just about "someone else's computer"; it's about being able to customise what we want/need. (Illustrate with AWS storefront ikons). 
Main players: AWS, Azure, Google Cloud, Alibaba Cloud, IBM cloud.

### Before the cloud: 
* getting space on IT rack to run a model took 6 weeks (not including business case time). This is a Lloyds Bank example. 
* Impossible to iterate; 
* inflexible on configuration.
* Upfront requirements. 
* Security owned by IT dept. 
* Tribal tech knowledge.
### Now: 
* grumble at 30 min wait. 
* Rapid delivery and iteration. 
* Buckets of credits. 
* Shared security model. 
* Free training for all.

Holly recommends Azure Free training courses (she would, she works for Microsoft). Classic Friday afternoon courses with good hands on experience. (Google & AWS also good).

The Cloud for Data People

### Storage and Data Warehouses
* Azure Data Lake Storage (ADLS)
* Binary large object (BLOB)
* SQL DW

### Compute
* VMs
* Azure Kubernetes Service

### DS
* Databricks
* Azure ML
* Power BI

(I have not listed the AWS and Google equivalents - we're a Microsoft org. Basically AWS and Google have competitor products for all of these. And other companies will do as well).

## Apache Spark
* Holly showed Apache spark github pages and explained the principles of open source.

## Buzzwords ( Holly opened up to all in chat to demystify)
* Distributed computing: When we have compute, we don't get a bigger machine, we add bigger machines. This is called scaling horizontally (more detail later)
* Docker: have you ever spent 100 years setting up things for a new colleague (massive faff!). Docker is basically a way of building a blue print for this and installing it everywhere.
* CICD (continuous integration and continuous deployment) - managing the lifecycle of your code and ensuring version controls are managed/maintained. Way to encourage

## 1) Core features of Spark
Databricks Ecosystem: a unified data analytics platform for accelerating innovation across data engineering, data science and analytics
* ML flow - does tracking and model mgt. (This helps collaborative working)
* If you love pandas leaping to spark is a challenge; koalas can help.
* Redash - way of visualising colossal data. 
* DeltaLake - you can time travel with this data and look at thing and how they changed. Possibly also helps with asset compliance.
* Databricks competitors are: 

### Four challenges for unlocking business value:
* Data is messy siloed and slow
* ML is hard. Production is harder.
* BI is limited to a fraction of data (so true and often we don't even know sample vs population!! argh!)
* Lack of enterprise readiness. (v. true for us!)

## Apache Spark
 - standard unified analytics engine for Big Data processing
 - largest open source project
 - benefits: fast (faster than hadoop); easy to use; designed for throughput; unified

### Spark API
* There is Spark SQL and DataFrames; Streeming and MLLlib.
* Lots of abstraction. (Some of this went over my head).
* Core API which is how I interact: SQL, Python, R, Scala, Java (focus on SQL and Python)

### Spark Execution
* Each action is a "job"; broken into stages and tasks. 
* Spark unpacks them and works out how to run them to complete a job.

### Spark Clusters (The main concepts of how a Spark Cluster work.)
* Think of this as a box of computation. 
* The driver is responsible for how your code runs.
* retaining, chunking up, sending to different "workers". The driver is the "brain" of the operation.
* Fixed number of executors at any one point. Spark partitions are used to partition.
* Executor carries out work assigned by driver. Each executor has a number slots which in turn get a task running in them.

### Work through Notebook 1.2

## Spark SQL

Spark SQL is a module used for structured data processing with multiple interfaces.
H showed examples of SQL and Spark SQL syntax.

Spark SQL executes all queries on the same engine. (SQL Queries; Python DataFrame API; Scale DataFrame API)
I type "select *"....this goes to spark engine...spark takes it and works out the best way to optimise the query plans. It goes and makes RDDs (resilient distributed datasets) which then go and get executed.

## DataFrames

A DataFrame is a distributed collection of data grouped into name columns.
A spark DF can be split up and sent to different workers.
A pandas dataframe is fat and heavy and can't be split.

Two types of methods with spark DataFrames: actions and transformations

### DataFrame actions are methods that trigger computation.
df.count(), df.collect(), df.show() forces spark to run


### DataFrame transformations are methods that return a new DataFrame and are lazily evaluated

The .show() forces spark to evaluate

A DataFrame is immutable.

## SparkSession
The spark session is the single entry point to all DataFrame API functionality. 
Automatically created in a Databricks notebook as the variable spark.

Lab - notebook 1.3


## 1.4 Reader and Writer
* You normally bookend your pipeline with a read and write.
* CSV is readable by lots of programmes, poorly optimised for big data
* Parquet is good tool of choice. Columnar storage. Not readable by humans. Has a meta file  which helps infer a schema. Harder to corrupt - you can't just open and modify it.
* Delta is a file format that sits on top of parquet. Designed to be used by Apache Spark to build robust data lakes.

DataFrame reader/ writer is the interface used to load from or write to a DataFrame from external storage systems.

User defined schemas help improve performance as
* Do Lab 1.4

## DataFrame & Columns

* slide comparing python and scale syntax
* You can create cols from an expression (Eg add up, multiply)

*Do Lab 1.5

# 2.1 Aggregation

### groupBy in a distributed setting
* Data gets seperated to workers, sent by driver. A parial calculation will take a while longer to run.
* There are lots of built in functions. (Use the documentation!)
* Approx_count_distinct is useful (never encountered this before)

# 2.2 Dattimes
Not covered in detail by Holly. There's a notebook.
There are lots of patterns. There is a symbol for era and all sort of wierd times.

### Complex Functions
2.3 String Functions
Explode function for each item in array (sounds cool).


# 2.5 User Defined Functions
* Custom transformation function
* Spark struggles to look inside and optimise.
* It will run on driver node. Slow and expensive.
* It must be serialised and sent to executors.

Recap: what's happening under the hood. - Optimiser  -RDD - Executor.
This means UDFs need to be vectorised in order to not be mega slow. DOn't do a row at a time UDF. It takes a long time.

#Spark Architecture

Analogy:
Cluster = classroom
Driver = teachroom
Executor = desk with two students
Core = 1 student

Hmm, not sure I like this analogy. It's a bit wierd......


Narrow transformations: select, filter, cast, union
Wide transformations: distinct, groupBy, sort, join

Shuffle introduces stage boundaries between narrow and wide transformation.
The concept is a shuffle write and a shuffle read. This means it needs to write the data out in memory. So subsequnet executions can reuse shuffle files.

Cache can be used to explicitly achieve the same thing.
Caching is basically storing in the cluster.
So if we add a "cache read", the subsequent iterations draw on the cached data.

Best practice for caching:
* don't cache unless you're sure the DataFrame will be used multiple times.
* Omit unneeded cols to reduce the storage footprint
* After calling cache() ensure all partitions are accessed with last action eg.count
* Evict DataFrame from cache with no longer needed.

# 3.3 Query Optimisation

Spark UI tab useful to see the stages.

#Questions
When to use Spark and when not?
Big chunky data; and nested stuff and image and video stuff.
Don't use it for small data.

##Keep learning
 - get familiar wtih the skills that are useful for my type of work.
 - carve it out for what is good for me.
 - more general knowledge - OReilly book to download, spark 3.0 updated; more solid foundations.
 - This was meant to be a 2 day course, so you went quickly!





