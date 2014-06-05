## Wikipedia Miner

As an input Wikipedia Miner requires [Wikipedia Dump](Resources#wikipedia-dumps)

* [[Hadoop configuration]]
* [[Wikipedia miner configuration]]
* [[Wikipedia Miner summary files]]

## Stanford Parser

* Stanford Parser - http://nlp.stanford.edu/software/lex-parser.shtml
* Penn Treebank II Tags - http://bulba.sdsu.edu/jeanette/thesis/PennTags.html
* Stanford typed dependencies manual - http://nlp.stanford.edu/software/dependencies_manual.pdf, http://www.surdeanu.info/mihai/teaching/ista555-fall13/readings/PennTreebankConstituents.html

## Ruby programming language

* Install RVM - http://rvm.io/
* Install Ruby v. 1.9.2 using rvm (this version is outdated, but don't worry):
```
rvm install 1.9.2
rvm use 1.9.2 --default
```
* Running `ruby --version` should give you:
```
ruby 1.9.2p320 (2012-04-20 revision 35421) [x86_64-linux]
```

Ruby is now installed with the correct version. But we also need to install Bundler, a Ruby dependency
system. This is as easy as:

```
gem install bundler
```

What is more, each subproject has its own set of dependencies. To install the required dependencies,
a `bundle` command have to be run in each subproject, e.g. in `rlp`

```bash
rlp$ bundle
```

This can take several minutes, since the dependencies have to downloaded and installed.

## Virtuoso installation

The [installation and loading of the data into
Virtuoso](http://apohllo.pl/blog/virtuoso-installation-in-debian) is provided on Aleksander's blog.
