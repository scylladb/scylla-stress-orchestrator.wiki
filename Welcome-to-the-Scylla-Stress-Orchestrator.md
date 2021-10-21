Welcome to the scylla-stress-orchestrator wiki!

The orchestrator, or in short, SSO, was created to simplify
running benchmarks and measurements of ScyllaDB and additional
tools (like the io-tester, diskplorer and even Cassandra).

The easiest way to start is to follow the main readme, which
creates a test directory, where you can configure the cluster 
resources by editing a Terraform variable.tf file with the datacenter,
usernames, number of cluster members and loaders. 

provision_terraform command create all of the resources, including 
Promethues/Grafana and the loader generators.

Next, you can customize multiple benchmark files, check the example.
No need to provision again every time, just run the benchmark.

The results are saved in a new subdirectory, so it's easy to run
many tests. The fully HDR result is saved, thus finally, we have
a tool that tracks accurately the P99 results and accumulate all
of the clients together.

Here are some screenshots from the execution.

