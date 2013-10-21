=== Hadoop Tutorials ===

* http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/ - single node
* http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-multi-node-cluster/ - cluster

=== Install Java (if not prestent) ===

If you wish to use the official Oracle Java, you have to [[http://www.oracle.com/technetwork/java/javase/downloads/index.html|download it manually]]. However openjdk and other installations should work fine with hadoop.

Direct download & install from command line:
{{{
sudo wget --no-cookies --header "Cookie: gpw_e24=http%3A%2F%2Fwww.oracle.com" http://download.oracle.com/otn-pub/java/jdk/7u40-b43/server-jre-7u40-linux-x64.tar.gz
sudo tar -xzf server-jre-7u40-linux-x64.tar.gz
sudo ln -s jdk1.7.0_40 java-7-sun-amd64
sudo chown -R root:root java-7-sun-amd64
sudo rm server-jre-7u40-linux-x64.tar.gz
}}}

=== Users and groups ===

{{{
sudo groupadd hadoop
sudo useradd hduser
sudo usermod -G hadoop hduser
sudo mkdir /home/hduser
sudo chown hduser:hadoop /home/hduser
}}}

=== SSH access ===

Setup password-less access to the account:
{{{
sudo su - hduser
ssh-keygen -t rsa -P "" -f ~/.ssh/id_rsa
cat $HOME/.ssh/id_rsa.pub >> $HOME/.ssh/authorized_keys
ssh localhost
exit # from pseudo-remote session
exit # from hduser session
}}}

=== Hadoop  Installation ===

Install from [[http://ftp.ps.pl/pub/apache/hadoop/common/hadoop-1.2.1/|sources]] - hadoop (without bin):
{{{
cd /usr/local
sudo wget http://ftp.ps.pl/pub/apache/hadoop/common/hadoop-1.2.1/hadoop-1.2.1.tar.gz
sudo tar xzf hadoop-1.2.1.tar.gz
sudo mv hadoop-1.2.1 hadoop
sudo chown -R hduser:hadoop hadoop
}}}

=== tmp directory ===

{{{
sudo mkdir -p /home/hadoop/tmp
sudo chown hduser:hadoop /home/hadoop/tmp
sudo chmod 750 /home/hadoop/tmp
}}}

=== .bashrc configuration ===

{{{
sudo su - hduser
echo '
export HADOOP_PREFIX=/usr/local/hadoop
export JAVA_HOME=/usr/lib/jvm/java-6-openjdk-amd64
export PATH=$PATH:$HADOOP_PREFIX/bin
' > ~/.bashrc
}}}

=== Hadoop JAVA_HOME ===

{{{
sed -i -e "s/# export JAVA_HOME.*/export JAVA_HOME=\/usr\/lib\/jvm\/java-6-openjdk-amd64/" /usr/local/hadoop/conf/hadoop-env.sh 
exit # hduser session
}}}

=== Hadoop Site conf ===

core-site.xml:
{{{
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
}}}

mapred-site.xml:
{{{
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
}}}

hdfs-site.xml
{{{
echo '<?xml version="1.0"?>
<?xml-stylesheet type="text/xsl" href="configuration.xsl"?>
<configuration>
<property>
  <name>dfs.replication</name>
  <value>2</value>
</property>
</configuration>
' > /usr/local/hadoop/conf/hdfs-site.xml
}}}

=== HDFS format ===

Only on master:
{{{
hadoop namenode -format
}}}

=== Server/slave config ===

{{{
echo 'klon.wzks.uj.edu.pl' > conf/masters
}}}

{{{
echo 'klon.wzks.uj.edu.pl
node136' > conf/slaves
}}}

=== Copy ID to slaves ===

{{{
ssh-copy-id -i $HOME/.ssh/id_rsa.pub hduser@node136
}}}

[[resources]]