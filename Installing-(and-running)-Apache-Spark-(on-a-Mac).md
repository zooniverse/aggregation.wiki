This page is a step by step set of instructions for installing (and running) Apache Spark. I'm trying to install it on my Mac, so the steps below are geared towards a Mac but should probably be useful if you are using Linux as well. There is plenty of stuff already written online but this is a place for me (Greg) to keep my thoughts straight (and hopefully will be useful to others as well).

- install Hadoop
http://www.michael-noll.com/tutorials/running-hadoop-on-ubuntu-linux-single-node-cluster/
* Probably best to use the stable version (2.2)
http://mirror.ox.ac.uk/sites/rsync.apache.org/hadoop/common/stable2/
* I've found some other stuff online about installing Hadoop specifically for a Mac but it appears to be unnecessary and the above page seems to have all that you need (it even mentions Mac specific stuff)
* The tutorial is slightly out of date so some referred-to files have been moved around. Specifically, the files that are supposedly at /usr/local/hadoop/conf/ (so hadoop-env.sh etc.) are actually at
/usr/local/hadoop/etc/hadoop
* The scripts for starting up Hadoop and terminating (start-all.sh and end-all.sh) are deprecated and Hadoop tells you to use start-dfs.sh and start-yarn.sh. I don't know if using start-all.sh causes problems (but I'm doing it anyways for now)
* An alternative way to install is using Brew (for Macs only) - I will look into this later
http://boatboat001.com/index.php/blogs/view/setting_up_a_hadoop_cluster_under_mac_os_x_mountain
* Groups in Macs don't seem to work exactly the same way they do in Linux, so I just ignored anything doing with groups and that seemed to work fine

- install Spark
http://mbonaci.github.io/mbo-spark/ (this is for a standalone installation)
* Whole bunch of required software - will just list the ones that will probably cause trouble
1. Scala (the language that Spark is mostly written in)
use Homebrew to install Scala (instructions for installing Homebrew are at the bottom of http://brew.sh)
(I think after installing Homebrew, you need to run "brew doctor", before you run "brew install scala")
2. Maven - anything earlier than OS 10.9 should already have maven installed (try "mvn -version" to check) and otherwise, you can install using Homebrew

The command for starting the stand-alone version of Spark is
MASTER=spark://localhost:7077 ./spark-shell

Using MongoDB with Hadoop (hopefully to help with Spark)
* there is a MongoDB-Hadoop connector at
http://docs.mongodb.org/ecosystem/tutorial/getting-started-with-hadoop/
the main things are to check out the Git repository at
git clone https://github.com/mongodb/mongo-hadoop.git
* You need to use gradle to compile (because there isn't enough software to install already)
http://www.cerebro.com.au/2013/08/01/java-gradle-install-gradle-in-mac-osx/
Add this to your .bashrc file
GRADLE_HOME=/Users/greghines/Downloads/gradle-1.12
export GRADLE_HOME
export PATH=$PATH:$GRADLE_HOME/bin



Using MongoDB with Spark
http://codeforhire.com/2014/02/18/using-spark-with-mongodb/
* Install SBT - "brew install sbt"
* Install mongoDB - "brew install mongodb"