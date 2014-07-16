### Original description

[Obtaining wikipedia data](https://github.com/dnmilne/wikipediaminer/wiki/Obtaining-wikipedia-data)

### Start the Hadoop services (on master server)

```bash
cd /usr/local/hadoop
bin/start-dfs.sh
bin/start-mapred.sh
```

### Upload files

Check [[resources]] on how to get Wikipedia dump (enwiki-latest...xml).

```bash
bin/hadoop fs -mkdir input
bin/hadoop fs -mkdir output
bin/hadoop fs -put en-sent.bin input
bin/hadoop fs -put languages.xml input
bin/hadoop fs -put enwiki-latest-pages-articles.xml input
```

### Start miner process

```bash
bin/hadoop jar wikipedia-miner-hadoop.jar org.wikipedia.miner.extraction.DumpExtractor input/enwiki-latest-pages-articles.xml input/languages.xml en input/en-sent.bin output
```

### Obtain summaries

```bash
bin/hadoop fs -get output/final
```

[[resources]]