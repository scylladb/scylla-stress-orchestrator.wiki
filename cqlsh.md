# cqlsh

Using csqlsh CQL commands on a cluster can be executed.

The following snippit contains an example of how to use it.
```python
from scyllaso.cql import cqlsh

cqlsh = cqlsh(public_ip, user, ssh_options)
cqlsh.exec(
"""
<your query>
""")
```
