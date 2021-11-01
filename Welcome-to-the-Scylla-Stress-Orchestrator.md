# What is Scylla Stress Orchestrator

The Scylla Stress Orchestrator is a tool that simplifies running benchmarks for Scylla and Cassandra. It takes care of 
provisioning the environments using Terraform. And has integration for benchmark tools like cassandra-stress and 
scylla-bench.

The idea behind the Scylla Stress Orchestrator is to create a set of high level Python3 building blocks which make it 
easy to create simple and complex benchmarks. By default, some example scripts are provided when generating a benchmark,
but this is useful mostly as a starting point.

## Installation

Ubuntu prerequisites:

    sudo apt-get -y update
    sudo apt-get -y install python3
    sudo apt-get -y install python-is-python3
    sudo apt-get -y install pip
    sudo apt-get -y install openssh-client

Scylla Stress Orchestrator can be installed using `pip`:

    pip install scyllaso

To verify if Scylla Stress Orchestrator is correctly installed, type the following command:

    generate_benchmark --help

And you should see help of the `generate_benchmark` command.

Add the following to `~/.bashrc`

    export AWS_ACCESS_KEY_ID=<ID>
    export AWS_SECRET_ACCESS_KEY=<SECRET_KEY>

## Generate a benchmark

The Scylla Stress Orchestrator has a tool to generate a benchmark from set of built-in templates. To generate a 
benchmark with name `mybenchmark`, execute the following command:

    generate_benchmark mybenchmark

After this command has been executed, a new directory called `mybenchmark` is created. The nex step is:  

    cd mybenchmark

The 'mybenchmark' directory contains everything you  need to run the benchmark including the logic to provision and
unprovision the EC2 resources  like security groups, key pairs, the instances of the load generators, ScyllaDB 
and Prometheus. 

Part of the generated files is a public/private keypair which is used to provide access to the created instances.

To see which other templates are available, run:

    generate_benchmark --list
    default
    cassandra4-scylla-comparison

If you want to use the `cassandra4-scylla-comparison` as template, execute the following command:

    generate_benchmark --template cassandra4-scylla-comparison mybenchmark

We'll use the default template for now.

## Changing the settings

To change the settings for the EC2 environment, have a look at the `ec2-scylla/variables.tf` file. You can change for 
example the number and type of load generator instances and scylla cluster nodes. 

By default, there are:
- 1 cluster node of type i3.2xlarge 
- 2 load generators of  c5.4xlarge
- 1 prometheus instance of type c5.xlarge (no powerful instance is needed).

ScyllaDB is designed to work well with the i3 and i3en family of instances. For an overview of the different 
flavors of EC2 instances, please check the following page: https://instances.vantage.sh

You can also play with different flavors and versions of Scylla by modifying the scylla_ami variable in the 
`ec2-scylla/variables.tf` 

### Modifying the schema

The `cassandra-stress.py` uses the `stress_profile.yaml` as the schema. By default, a replication factor of
1 is used, but if you have a cluster of machine, you need to increase this number. Typically, a replication factor of 
3 or higher is used depending on your requirements.

The default schema is a simple key/value with a value of 1024 bytes. 

## Creating the environment

After you have changed the Terraform settings, it is time to provision the resources. This can be done using the 
following command:

    provision_terraform

After a few minutes, you should get a listing of the created EC2 instances.
                                                                                                                                  
    09:32:43 INFO  Outputs:                                                                                                                           
    09:32:43 INFO                                                                                                                                  
    09:32:43 INFO  cluster_private_ips = [
    09:32:43 INFO    "172.31.16.47",
    09:32:43 INFO  ]
    09:32:43 INFO  cluster_public_ips = [
    09:32:43 INFO    "18.220.180.108",
    09:32:43 INFO  ]
    09:32:43 INFO  loadgenerator_private_ips = [
    09:32:43 INFO    "172.31.14.110",
    09:32:43 INFO    "172.31.8.176",
    09:32:43 INFO  ]
    09:32:43 INFO  loadgenerator_public_ips = [
    09:32:43 INFO    "3.138.143.220",
    09:32:43 INFO    "3.144.228.119",
    09:32:43 INFO  ]
    09:32:43 INFO  prometheus_public_ip = [
    09:32:43 INFO    "3.21.230.136",
    09:32:43 INFO  ]

You can directly connect to these machines using ssh, e.g.: 

    ssh -i key centos@18.220.180.108
    ssh -i key ubuntu@3.144.228.119

And you can keep track of what happens in the cluster by accessing Prometheus in your browser. In this case you open
`3.21.230.136:3000` in your browser.

## Running a cassandra-stress benchmark

To run a cassandra-stress throughput benchmark, execute the following command:

    ./cassandra-stress.py

The first time this test runs, it will install cassandra-stress on the load generators and will take a bit of extra time.

First it will insert 10M entries. And then will run a throughput benchmark for 12 minutes including 2 minutes of warmup. 

When many items need to be inserted, it is best to split the cassandra-stress.py script on 2 parts. In the first 
part you do the insertion of the data and in the second part you do the actual benchmark. This way you don't need
to fill up the cluster for every run.

TBD:Concurrency

    rate = f'threads=200'

When using more powerful instances, make sure you increase the concurrency. Otherwise, the throughput will be limited. 
There are no hard rules, so just keep increasing concurrency until you don’t get any increase in throughput. Keep in 
mind that in cassandra-stress, asynchronous requests are not supported and if you need 200 concurrent requests, you 
need 200 concurrent threads. Scylla-bench doesn't suffer from this problem because it makes use of goroutines.

By default, the benchmark will execute 100% writes. To change the to 100% reads, look for the 
section containing '#Workload configuration' and you will see something like this:

    # Workload configuration
    # 100% writes.
    ops = "ops(write=1)" 
    # 100% reads.
    # ops = "ops(read=1)"
    # 25% writes and 75% reads.
    # ops = "ops(write=1,read=3)"

To use a different workload, comment out the inappropriate line and uncomment the appropriate line.

For more information about how to configure cassandra-stress, check the following [page](https://docs.scylladb.com/operating-scylla/admin-tools/cassandra-stress/).

## Analyzing the results

The results of the benchmarks can be found in ‘trials/dummy-benchmark’. For each run of the benchmark a new director 
is created using the start data of the benchmark e.g.

    trials/dummy-benchmark/        26-10-2021_10-09-56/

In this directory you can find many files. The one that is most important is called trimmed_profile-summary.txt. It 
contains the merged data from the different load generators where the measurements during the warmup period have been 
removed.

When we open the summary file, we'll see something like this:

    insert-st.TotalCount=73138932
    insert-st.Period(ms)=609055
    insert-st.Throughput(ops/sec)=120085.92
    insert-st.Min=777216
    insert-st.Mean=3273142.47
    insert-st.StdDev=3098386.09
    insert-st.50.000ptile=2107391
    insert-st.90.000ptile=8347647
    insert-st.99.000ptile=14696447
    insert-st.99.900ptile=17530879
    insert-st.99.990ptile=19906559
    insert-st.99.999ptile=22429695
    insert-st.Max=29523967

You can see the throughput is 120K TPS and e.g. the p99 is 14.7 ms (the time units are in nanoseconds).

A typical error in benchmarks when multiple load generators are involved, is that the engineers will average the 
percentiles, but this is not sound. To correctly determine the percentiles, the latency distributions of the load 
generators need to be merged and then the percentiles need to be determined. Luckily that is already done for you.

## Analyzing the Scylla Monitoring data

By default, at the end of the benchmark, all the data collected by Prometheus is downloaded in the directory 
of our benchmark. So you can analyze the Prometheus data after environment already has been destroyed.

To show the collected data, first we need to make sure that Docker is installed. On Ubuntu based systems this
can be done using

    sudo install -y docker.io

To start Scylla Monitoring:

    scylla_monitoring_start trials/dummy-benchmark/latest/data/

This will start a local Docker instance that runs the Scylla Monitor software. The first time you run scylla_monitor, 
it can take a few minutes because the docker image needs to be downloaded. Once the command has completed, you should 
see something like this:

    Start completed successfully, check http://localhost:3000
    11:25:43 INFO  -------------[ Starting Scylla Monitoring: done ]-------------

Open http://localhost:3000 in your browser, and you can see collected Prometheus results in Grafana.

To terminate Scylla Monitoring, enter the following command:

    scylla_monitoring_stop 

## Running a cassandra-stress latency test

By default, a throughput test is run. Which means that the load generators will not send requests with a fixed rate, 
but as soon as a request completes, the next request is send.

But in a lot of cases you want to know what kind of latency you get for a fixed rate of request. This is called a 
latency test. To convert the benchmark in a latency test, look up the following lines:

    # Configuration for throughput test
    rate = f'threads=200'
    # Configuration for a latency: fixed number of requests per second
    # rate = f'threads=200 fixed="2000/s"'

Comment out the first line containing rate and uncomment the second line. This will convert the test into  latency test.

Coordinated omission is a problem in the benchmark methodology whereby the worst latencies are 
omitted. As a consequence the latency distribution look a lot better than it actually is.
Coordinated omission happens when requests are sent at a fixed rate and when some requests 
take a lot longer than the interval between request. Both cassandra-stress and scylla-bench 
do not suffer from this coordinated omission problem. When comparing the results with other 
benchmark tools, verify that the these tools do not suffer from coordinated omission; otherwise 
the comparison will not be fair.

## Destroying the environment
After you are done with running benchmarks, execute the following command to destroy all the resources. 

    unprovision_terraform

This includes the EC2 instances, the keypair, security groups etc. After the command has completed successfully,
you should see something like this:

    09:52:19 INFO  Destroy complete! Resources: 10 destroyed.                                                                                        
    09:52:19 INFO

If you forget to run this command, you could run into a large bill! In the cloud you don’t pay for what you use, 
but you pay for what you don’t shut down.
