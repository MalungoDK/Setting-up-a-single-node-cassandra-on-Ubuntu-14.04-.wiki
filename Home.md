Welcome to the Setting-up-a-single-node-cassandra-on-Ubuntu-14.04- wiki!

I have been working on my final project at the university, and setting up a cassandra cluster was part of the project requirements in order to do the experiment. I have followed some tutorial online, and some of them are listed on the references bellow. however, most of the tutorials that are available online were done on networks without a proxy server. Hence, I had to add some commands from other sources in order to make it run on my university network which is under a very secured proxy server. 

I would like to share how I got cassandra to work in a network with the proxy server. In my setup, I have more than one node, however, I will first share how to set it up on a single node.

**# Installing Java**

In order to install cassandra I needed to install Java 7 or 8, but I used Java 7 instead.

**sudo apt-get update**
**sudo apt-get install openjdk-7-jdk**

**## Installing Cassandra**
After installing Java 7, I then added DataStax Community repository to the source files 

echo "deb http://debian.datastax.com/community stable main" | sudo tee -a /etc/apt/sources.list.d/cassandra.sources.list

After adding the repository, I had to add the DataStax repository key to my aptitude trusted key. However, Because I was working in a network under proxy server, I had to do some extra effort which is explained bellow.

## **Edit the /etc/apt/apt.conf**

**vi /etc/apt/apt.conf**

The content of this file should be the following

Acquire::http::proxy "http://username:password@ProxyIPAddress:Port/";

For example the file should look like:

Acquire::http::proxy "http://samba:1234@10.2.2.3:8080/";

Save and quit this file. After that, I had to export my http proxy.

**export http_proxy="http://username:password@ProxyIPAddress:Port"**

Again, I had to replace the fields on the commands with my details.




