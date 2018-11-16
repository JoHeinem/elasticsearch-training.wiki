# Task 1 - Create a cluster

Create a cluster with three nodes, where each node has the following characteristics:

Node 1:
  * the name of the node is node1
  * it joins my_cluster
  * it discovers the cluster via server1 or server2 or server3
  * binds and publishes to the site-local address (localhost/0.0.0.0)
  * set discovery.zen.minimum_master_nodes to 2
  * set the min and max heap size to 512m

Node 2:
  * the name of the node is node2
  * it joins my_cluster
  * it discovers the cluster via server1 or server2 or server3
  * binds and publishes to the site-local address (localhost/0.0.0.0)
  * set discovery.zen.minimum_master_nodes to 2
  * set the min and max heap size to 512m

Node 3:
  * the name of the node is node2
  * it joins my_cluster
  * it discovers the cluster via server1 or server2 or server3
  * binds and publishes to the site-local address (localhost/0.0.0.0)
  * set discovery.zen.minimum_master_nodes to 2
  * set the min and max heap size to 512m

Configure the settings in the appropriate config files (either elasticsearch.yml and jvm.options).

# Task 2 - Use Cluster API

Before you make changes to your cluster, let's start by understanding its current state. Use the Cluster State API to answer the following questions.

    What is the cluster name?
    How many nodes are there in the cluster?
    Which node is the elected master node?
    How many indexes are there in the cluster?
    How many shards does the index logs_server2 have? And in which node are they allocated?

You probably know the answers to these questions because you just configured the cluster manually, but these are great questions to ask about any cluster. 

# Task 3 - Create a custom Setup

Next, you will practice with deploying dedicated nodes. Let's say that we want node2 to be a dedicated master-eligible node and node1 and node3 to be dedicated data nodes.

For that stop all of your nodes that are still running
Update the configuration files on the three servers to reflect the above. You will need to set minimum_master_nodes to 1, because you will only have 1 master-eligible node. 

Once you are done with the configuration:
  * Start node2 first
  * Then start node3
  * Finally, start node1

Verify your nodes are configured the way you want: 

`GET _cat/nodes`