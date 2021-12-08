# Workload Prioritization

Scylla has an option to prioritize workloads. E.g. there could be some batch processing 
and it is fine if latency is higher and throughput is lower compared to some real time requests
that require the lowest latency and the highest throughput.  

This section contains information on how to configure Scylla workload prioritization and how 
to run cassandra-stress using workload prioritization.

For more information about workload prioritization, click the following 
[link](https://docs.scylladb.com/using-scylla/workload-prioritization/).

## Fix authentication
By default Scylla doesn't use authentication and this will lead to problems with creating
roles and service levels. So the first thing we need to is to configure the PasswordAuthenticator.

That is done in the following snippet:
```python
from scyllaso import scylla

cluster = Scylla(env['cluster_public_ips'], 
                 env['cluster_private_ips'], 
                 env['cluster_private_ips'][0], 
                 props, 
                 password_authenticator=True)
cluster.install()
cluster.start()
```

## Configuring workload prioritization

Workload prioritization is configured by assigning shares to a service level 
and attaching a user to that service level. 

This is done in the following snippet:
```python
from scyllaso.cql import cqlsh

cqlsh = cqlsh(  env['cluster_public_ips'], 
                props['cluster_user'], 
                props['ssh_options'], 
                username="cassandra", 
                password="cassandra")
cqlsh.exec(
f"""
DROP ROLE IF EXISTS my_user;
CREATE ROLE my_user WITH LOGIN=true AND PASSWORD='my_user';
DROP SERVICE_LEVEL IF EXISTS my_service_level;
CREATE SERVICE_LEVEL my_service_level WITH SHARES = 500;
ATTACH SERVICE_LEVEL my_service_level TO my_user;
""")
```
The code can safely be called multiple times because before creating the user and service level, 
they are first destroyed if they exist.

## Using the service level
The following snippet contains an example on how to run cassandra stress using the configured user. 
```python
cs = CassandraStress(env['loadgenerator_public_ips'], props)
cs.upload(profile)
cs.stress(f'user profile=./{profile} "{ops}" duration={duration} -pop seq=1..{items} -mode native cql3 user=my_user password=my_user -node {cluster_string} ')
```
The key part is 'user=my_user password=my_user'. 
