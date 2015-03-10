## Wikipedia Miner

As an input Wikipedia Miner requires [Wikipedia Dump](Resources#wikipedia-dumps)

* [[Hadoop configuration]]
* [[Wikipedia miner configuration]]
* [[Wikipedia Miner summary files]]

## Stanford Parser

* Stanford Parser - http://nlp.stanford.edu/software/nndep.shtml (latest) or http://nlp.stanford.edu/software/lex-parser.shtml
* Stanford models - http://search.maven.org/#browse|11864822
* Penn Treebank II Tags - http://bulba.sdsu.edu/jeanette/thesis/PennTags.html
* Stanford typed dependencies manual - http://nlp.stanford.edu/software/dependencies_manual.pdf, http://www.surdeanu.info/mihai/teaching/ista555-fall13/readings/PennTreebankConstituents.html

## Ruby programming language

* Install RVM - http://rvm.io/
* Install Ruby v. 1.9.2 using rvm (this version is outdated, but don't worry):
```
rvm install 1.9.2-p320
rvm use 1.9.2-p320 --default
```
* Running `ruby --version` should give you:
```
ruby 1.9.2p320 (2012-04-20 revision 35421) [x86_64-linux]
```
* Update rubygems
```
gem update --system
```
* Now you need to install `bundler` - Ruby dependency system
```
gem install bundler
```
* Each subproject has its own dependencies. When you run a script for the first time you should 
  issue `bundle` command, e.g. in `rlp` directory
```bash
bundle
```

This can take several minutes, since the dependencies have to be downloaded and installed.

## Virtuoso installation

The [installation and loading of the data into
Virtuoso](http://apohllo.pl/blog/virtuoso-installation-in-debian) is provided on Aleksander's blog.

## Berkeley DB

Berkeley DB is necessary to use Ruby Object Database. It is available as e.g. a Debian package:

```
sudo apt-get install libdb6.0-dev
```

Versions above and below 6.0 are OK, so try other versions if this particular one is not available in your system.

## OpenCyc

* Downoad server and extract - http://sourceforge.net/projects/opencyc/files/OpenCyc%204.0/
* Run by `opencyc-4.0$ ./scripts/run-cyc.sh`
* Issue `(enable-tcp-server :cyc-api 3601)` in the Cyc console - this will open the Cyc's API