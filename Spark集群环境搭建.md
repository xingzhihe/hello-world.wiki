# 环境 #
| ip | hostname | description|
| :-------------- | :------------ | :------------ |
| 192.168.80.1 | node-801 | NameNode,ResourceManager,Worker |
| 192.168.80.10 | node-8010 | SecondaryNameNode,DataNode,Worker |
| 192.168.80.20 | node-8020 | DataNode,Master |
| 192.168.80.30 | node-8030 | DataNode,Worker |
| 192.168.80.40 | node-8040 | DataNode,Worker |

&nbsp;&nbsp;操作系统：CentOS 7.1
<br>&nbsp;&nbsp;install lrzsz：`yum install -y lrzsz`
# 准备工作 #
## SSH免密登陆 ##
```
ssh-keygen -t rsa
cat id_rsa.pub >> authorized_keys

ssh root@192.168.80.30
scp id_rsa.pub root@192.168.80.1:/root/.ssh/id_rsa_30.pub
exit
cat id_rsa_30.pub >> authorized_keys
```
## 软件下载 ##
&nbsp;&nbsp;&nbsp;&nbsp;[jdk-8u152-linux-x64](http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)&nbsp;&nbsp;&nbsp;&nbsp;[scala-2.11.8](http://www.scala-lang.org/download/2.11.8.html)&nbsp;&nbsp;&nbsp;&nbsp;[hadoop-2.7.4](http://www.apache.org/dyn/closer.cgi/hadoop/common/hadoop-2.7.4/hadoop-2.7.4.tar.gz)&nbsp;&nbsp;&nbsp;&nbsp;[spark-2.1.2-bin-hadoop2.7](https://www.apache.org/dyn/closer.lua/spark/spark-2.1.2/spark-2.1.2-bin-hadoop2.7.tgz)
# JDK、SCALA #
```
tar -xzvf jdk-8u152-linux-x64.tar.gz

vi /etc/profile
    export JAVA_HOME=/home/jdk1.8.0_152
    export PATH=$JAVA_HOME/bin:$PATH
source /etc/profile

java -version



tar -xzvf scala-2.11.8.tgz

vi /etc/profile
    export JAVA_HOME=/home/jdk1.8.0_152
    export SCALA_HOME=/home/scala-2.11.8
    export PATH=$JAVA_HOME/bin:$SCALA_HOME/bin:$PATH
source /etc/profile

scala -version
```
# HADOOP #
`tar -xzvf hadoop-2.7.4.tar.gz`
<br>`mkdir /data/hadoop/tmp,/data/hadoop/hdfs/data,/data/hadoop/hdfs/name`
```
vi core-site.xml
    <property>
        <name>fs.defaultFS</name>
        <value>hdfs://192.168.80.1:9000</value>
    </property>
    <property>
        <name>hadoop.tmp.dir</name>
        <value>file:/home/hadoop/tmp</value>
    </property>
    <property>
        <name>io.file.buffer.size</name>
        <value>131702</value>
    </property>
```

# SPARK #