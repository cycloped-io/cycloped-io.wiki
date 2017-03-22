### Original description

[Obtaining wikipedia data](https://github.com/dnmilne/wikipediaminer/wiki/Obtaining-wikipedia-data)

### Start the Hadoop services (on master server)

```bash
cd /usr/local/hadoop
sbin/start-dfs.sh
sbin/start-yarn.sh
```

### Upload files

Check [[resources]] on how to get Wikipedia dump (enwiki-latest...xml).

```bash
export MINER_PATH=/path/to/wikipedia/miner
export DATA_PATH=/path/to/wikipedia/dump
bin/hadoop fs -mkdir input
bin/hadoop fs -mkdir output
bin/hadoop fs -put $MINER_PATH/en-sent.bin input
bin/hadoop fs -put $MINER_PATH/languages.xml input
bin/hadoop fs -put $DATA_PATH/pages-articles.xml input
```

### Start miner process

```bash
bin/hadoop jar $MINER_PATH/wikipedia-miner-hadoop.jar org.wikipedia.miner.extraction.DumpExtractor input/pages-articles.xml input/languages.xml en input/en-sent.bin output
```

### Monitoring 

* http://localhost:50070/ – web UI of the NameNode daemon
* http://localhost:50030/ – web UI of the JobTracker daemon
* http://localhost:50060/ – web UI of the TaskTracker daemon

### Obtain summaries

```bash
bin/hadoop fs -get output/final $DATA_PATH
```

[[resources]]