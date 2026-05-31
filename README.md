# repkv
A distributed key-value store (a networked dictionary) that keeps copies of its data across several nodes so it stays available and consistent even when individual machines crash. One leader handles writes, a 2-of-3 quorum confirms them, ZooKeeper elects a new leader if one dies, and replica recovery catches up nodes that come back.
