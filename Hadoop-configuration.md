### Hadoop Tutorials

* http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/ - single node
* http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/ - cluster

### Install Java (if not prestent)

If you wish to use the official Oracle Java, you have to [download it manually](http://www.oracle.com/technetwork/java/javase/downloads/index.html). However openjdk and other installations should work fine with hadoop.

Direct download & install from command line:
```bash
sudo wget --no-cookies --header "Cookie: oraclelicense=accept-securebackup-cookie" http://download.oracle.com/otn-pub/java/jdk/8u121-b13/e9e7ea248e2c4826b92b3f075a80e441/jdk-8u121-linux-x64.tar.gz
sudo tar -xzf jdk-8u121-linux-x64.tar.gz
sudo ln -s jdk1.8.0_121 java-8-sun-amd64
sudo chown -R root:root java-8-sun-amd64
sudo rm jdk-8u121-linux-x64.tar.gz
```

### Users and groups

```bash
sudo groupadd hadoop
sudo useradd hduser
sudo usermod -G hadoop hduser
sudo mkdir /home/hduser
sudo chown hduser:hadoop /home/hduser
```

### SSH access

Setup password-less access to the account:
```bash
sudo su - hduser
ssh-keygen -t rsa -P "" -f ~/.ssh/id_rsa
cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys
ssh localhost
exit # from pseudo-remote session
exit # from hduser session
```

### Hadoop  Installation

Install from [sources](http://ftp.ps.pl/pub/apache/hadoop/common/hadoop-2.7.3/hadoop-2.7.3.tar.gz) - hadoop (without bin):
```bash
cd /usr/local
sudo wget http://ftp.ps.pl/pub/apache/hadoop/common/hadoop-2.7.3/hadoop-2.7.3.tar.gz?pphdjecjmglnophd
sudo mv hadoop-2.7.3.tar.gz\?pphdjecjmglnophd hadoop-2.7.3.tar.gz
sudo tar xzf hadoop-2.7.3.tar.gz
sudo mv hadoop-2.7.3 hadoop
sudo chown -R hduser:hadoop hadoop
```

### tmp directory

```bash
sudo mkdir -p /home/hadoop/tmp
sudo chown hduser:hadoop /home/hadoop/tmp
sudo chmod 750 /home/hadoop/tmp
```

### .bashrc configuration

**Make sure that the main Hadoop process has the same env. settings!**

```bash
sudo su - hduser
echo '
export HADOOP_PREFIX=/usr/local/hadoop
export JAVA_HOME=/usr/lib/jvm/java-6-openjdk-amd64
export PATH=$PATH:$HADOOP_PREFIX/bin
export LC_ALL=en_US.UTF-8
export LANG=en_US.UTF-8
export LANGUAGE=en_US.UTF-8
' > ~/.bashrc
```

### Hadoop JAVA_HOME

```bash
sed -i -e "s/# export JAVA_HOME.*/export JAVA_HOME=\/usr\/lib\/jvm\/java-6-openjdk-amd64/" /usr/local/hadoop/conf/hadoop-env.sh 
exit # hduser session
```

### Hadoop Site conf

core-site.xml:
```bash
sudo su - hduser

echo '<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
<property>
  <name>hadoop.tmp.dir</name>
  <value>/home/hadoop/tmp</value>
  <description>A base for other temporary directories.</description>
</property>

<property>
  <name>fs.default.name</name>
  <value>hdfs://klon.wzks.uj.edu.pl:54310</value>
</property>
</configuration>
' > /usr/local/hadoop/conf/core-site.xml
```

mapred-site.xml:
```bash
echo '<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
<property>
  <name>mapred.job.tracker</name>
  <value>klon.wzks.uj.edu.pl:54311</value>
</property>
<property>
  <name>mapred.child.java.opts</name>
  <value>-Xmx1536</value>
</property>

</configuration>
' > /usr/local/hadoop/conf/mapred-site.xml
```

hdfs-site.xml
```bash
echo '<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
<property>
  <name>dfs.replication</name>
  <value>2</value>
</property>
</configuration>
' > /usr/local/hadoop/conf/hdfs-site.xml
```

### HDFS format

Only on master (as hduser):
```bash
/usr/local/hadoop/bin/hadoop namenode -format
```

### Server/slave config

Assuming we have the following nodes:
* **klon** - master
* **node136** - slave

```bash
echo 'klon.wzks.uj.edu.pl' > conf/masters
```

```bash
echo 'klon.wzks.uj.edu.pl
node136' > conf/slaves
```

### Copy ID to slaves

```bash
ssh-copy-id -i $HOME/.ssh/id_rsa.pub hduser@node136
```

[[resources]]