# Testing Cassandra

Cassandra 3.x and Cassandra 4.x can be tested with the Scylla Stress Orchestrator. Below you can see a fully working example.
 
```python3
#!/bin/python3

import sys
import os

sys.path.insert(1, f"{os.environ['SSO']}/src/")

from scyllaso import common
from scyllaso.cs import CassandraStress
from scyllaso.cassandra import Cassandra
from scyllaso.common import Iteration

props = common.load_yaml('properties.yml')
env = common.load_yaml('environment.yml')
 
cluster_private_ips = env['cluster_private_ips']
cluster_string = ",".join(cluster_private_ips)

iteration = Iteration("dummy-benchmark")

cassandra = Cassandra(env['cluster_public_ips'], env['cluster_private_ips'], 
    props, cassandra_version="4.0-beta4")
cassandra.install()
cassandra.start()

cs = CassandraStress(env['loadgenerator_public_ips'], props, scylla_tools=False)
cs.install()
cs.prepare()
cs.upload("stress_example.yaml")

items = 10_000

# insert the data.
cs.insert("stress_example.yaml", items, cluster_string)
 
# run the stress test
cs.stress(f'user profile=./stress_example.yaml "ops(insert=1)" duration=2m -pop seq=1..{items} -mode native cql3 -rate threads=200 -node {cluster_string}')  

cs.collect_results(iteration.dir)
```
