### Original description

[Obtaining wikipedia data](https://github.com/dnmilne/wikipediaminer/wiki/Obtaining-wikipedia-data)

### Start the Hadoop services (on master server)

```bash
bin/start-dfs.sh
bin/start-mapred.sh
```

### Upload files

Check [[resources]] on how to get Wikipedia dump (enwiki-latest...xml).

```bash
hadoop fs -mkdir input
hadoop fs -mkdir output
hadoop fs -put en-sent.bin input
hadoop fs -put languages.xml input
hadoop fs -put enwiki-latest-pages-articles.xml input
```

### Start miner process

```bash
hadoop jar wikipedia-miner-hadoop.jar org.wikipedia.miner.extraction.DumpExtractor input/enwiki-latest-pages-articles.xml input/languages.xml en input/en-sent.bin output
```

### Obtain summaries

```bash
hadoop fs -get output/final
```

[[resources]]