# What is Scylla Stress Orchestrator

The scylla stress orchestrator is a tool that simplifies running benchmarks for Scylla and Cassandra. It takes care of 
provisioning the environments using Terraform and has integration for cassandra-stress and scylla-bench.

The idea behind the Scylla Stress Orchestrator is to create a set of high level Python3 building blocks which make it 
easy to create simple and complex benchmarks.


## Installation

Ubuntu prerequisites:

    sudo apt-get -y update
    sudo apt-get -y install python3
    sudo apt-get -y install python-is-python3
    sudo apt-get -y install pip
    sudo apt-get -y install openssh-client

Scylla Stress Orchestrator can be installed using pip:

    pip install scyllaso

To verify if Scylla Stress Orchestrator is correctly installed, type the following command:

    generate_benchmark --help

And you should see help of the generate_benchmark command.

Another part that needs 

    export AWS_ACCESS_KEY_ID=<ID>
    export AWS_SECRET_ACCESS_KEY=<SECRET_KEY>

## How to generate a benchmark

The Scylla Stress Orchestrator has a tool to generate a benchmark from set of built-in templates. 

    generate_benchmark mybenchmark

After this command has been executed, a new directory called ‘mybenchmark’ is created. This contains everything you 
need to run the benchmark including the logic to provision and unprovision the EC2 resources like security groups, 
key pairs, the instances of the load generators, ScyllaDB and Prometheus.

Part of the generated files is a public/private keypair which is used to provide access to the created instances.

To see which other templates are available, run:

    generate_benchmark --list
    default
    cassandra4-scylla-comparison

## Changing the settings

To change the settings for the EC2 environment, have a look at the ‘ec2-scylla/variables.tf’ file. You can change for 
example the number and type of load generator instances and scylla cluster nodes. 

By default, there is:
- 1 cluster node of type i3.2xlarge 
- 2 load generators of  c5.4xlarge
- 1 prometheus instance of type c5.xlarge (no powerful instance is needed).

ScyllaDB is designed to work well with the i3 and i3en family of instances. For a good overview of the different 
flavors of ec2 instances, please check the following page: https://instances.vantage.sh

You can also play with different flavors and versions of Scylla by modifying the scylla_ami variable in the 
‘ec2-scylla/variables.tf’ 

## Creating the environment

After you have changed the Terraform settings, it is time to provision the resources. This can be done using the 
following command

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

You can directly connect to these nodes using ssh, e.g.: 

    ssh -i key centos@18.220.180.108

## Running a cassandra-stress benchmark

To run a cassandra-stress throughput benchmark, execute the following command:

    ./cassandra-stress.sh

The first time this test runs, it will install cassandra-stress on the load generators and will take a bit of extra time.

It will insert 10M entries. And then will run a throughput benchmark for 12 minutes including 2 minutes of warmup. 

TBD:Concurrency

    rate = f'threads=200'

When using more powerful instances, make sure you increase the concurrency. Otherwise, the throughput will be limited. 
There are no hard rules, so just keep increasing concurrency until you don’t get any increase in throughput. Keep in 
mind that in cassandra-stress, asynchronous requests are not supported and if you need 200 concurrent requests, you 
need 200 concurrent threads. Scylla-bench doesn’t suffer from this problem because it makes use of coroutines.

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
of our benchmark.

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

To terminate enter the following command:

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

todo: coordinated omission

## Destroying the environment
After you are done with running benchmarks, execute the following command to destroy all the resources. 

    unprovision_terraform

This includes the EC2 instances, but also the keypair, security groups etc. After the command has completed successfully,
you should see something like this:

    09:52:19 INFO  Destroy complete! Resources: 10 destroyed.                                                                                        
    09:52:19 INFO

If you forget to run this command, you could run into a nice bill! In the cloud you don’t pay for what you use, 
but you pay for what you don’t shut down.
