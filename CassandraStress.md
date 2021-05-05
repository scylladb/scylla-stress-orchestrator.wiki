`
# Getting started with CassandraStress

CassandraStress is a Python wrapper around the cassandra-stress tool. You just need to pass
it a set of ip addresses of the load-generator nodes.

```python
# Setup cassandra stress
cs = CassandraStress(load_generator_ips, props)
# downloads and installs cassandra-stress
cs.install()
cs.prepare()

# Total number of items.
items = 10_000_000

# upload the stress_example.yaml to the cassandra-stress load generators.
cs.upload("stress_example.yaml")

# Insert the test data.
cs.insert("stress_example.yaml", items, cluster_string)
 
# Actual work
cs.stress(f'user profile=./stress_example.yaml "ops(insert=1)" duration=2m -pop seq=1..{items} -mode native cql3 -rate threads=200 -node {cluster_string}')  

# collect the results.
cs.collect_results(iteration.dir)
```

# async_stress
The call to cs.stress is a synchronous call, i.e. the thread waits till the call to stress has completed. 
This is great for standard scenario's but sometimes it is more convenient to make an asynchronous call, so 
the calling thread can do something else. You could for example try to kill a Scylla node while test is 
running as is demonstrated in the example below.
```python
future = cs.async_stress(f'user profile=./stress_example.yaml "ops(insert=1)" duration=2m -pop seq=1..{items} -mode native cql3 -rate threads=200 -node {cluster_string}')  

sleep(180)

ssh = SSH(cluster_public_ips[0], props['cluster_user'], props['ssh_options'])
ssh.exec("sudo systemctl stop scylla-server")

# wait for completion.
future.join()

# collect the results.
cs.collect_results(iteration.dir)
```
Eventually you can synchronize on the completion of stress logic by calling the join on the 
return future.
