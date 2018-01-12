# 环境 #
| ip | hostname | description|
| :-------------- | :------------ | :------------ |
| 192.168.80.10 | node-8010 | myid:0 |
| 192.168.80.20 | node-8020 | myid:1 |
| 192.168.80.30 | node-8030 | myid:2 |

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
&nbsp;&nbsp;&nbsp;&nbsp;[kafka_2.11-1.0.0](https://www.apache.org/dyn/closer.cgi?path=/kafka/1.0.0/kafka_2.11-1.0.0.tgz)&nbsp;&nbsp;&nbsp;&nbsp;[zookeeper-3.4.11](https://www.apache.org/dyn/closer.cgi/zookeeper/)
# Zookeeper #
```
tar -xzvf zookeeper-3.4.11.tar.gz
mv zookeeper-3.4.11 /usr/local

cd /data
mkdir zookeeper
cd zookeeper
echo 0 > myid

cd /usr/local/zookeeper-3.4.11/conf
cp zoo_sample.cfg zoo.cfg
vi zoo.cfg
    dataDir=/data/zookeeper
    server.0=192.168.80.10:20881:30881
    server.1=192.168.80.20:20882:30882
    server.2=192.168.80.30:20883:30883

#其他两台机器同样操作，注意变换myid的值

cd /usr/local/zookeeper-3.4.11/
bin/zkServer.sh start

#确认zkServer状态
bin/zkServer.sh status
```
# Kafka#
`tar -xzf kafka_2.11-1.0.0.tgz`
<br>`mv kafka_2.11-1.0.0 /usr/local`
<br>`mkdir /data/kafka/logs`
```
cd /usr/local/kafka_2.11-1.0.0/config
vi server.properties
    broker.id=0
    listeners=PLAINTEXT://192.168.80.10:9092
    log.dirs=/data/kafka/logs
    num.partitions=3
    zookeeper.connect=192.168.80.10:2181,192.168.80.20:2181,192.168.80.30:2181

#其他两台机器同样操作，注意变换 broker.id的值

cd ../
./bin/kafka-server-start.sh config/server.properties &

./bin/kafka-topics.sh -zookeeper 10.1.1.20:2181,10.1.1.21:2181,10.1.1.22:2181 -list
./bin/kafka-topics.sh -zookeeper 10.1.1.20:2181,10.1.1.21:2181,10.1.1.22:2181 -topic test -replication-factor 2 -partitions 3 -create

./bin/kafka-console-producer.sh -broker-list 10.1.1.20:9092,10.1.1.21:9092,10.1.1.22:9092 -topic test
./bin/kafka-console-consumer.sh -zookeeper 10.1.1.20:2181,10.1.1.21:2181,10.1.1.22:2181 - from-begining -topic test

```

# SPARK #
```
tar -xzvf spark-2.1.2-bin-hadoop2.7.tgz

vi /etc/profile
    export JAVA_HOME=/home/jdk1.8.0_152
    export SCALA_HOME=/home/scala-2.11.8
    export HADOOP_HOME=/home/hadoop-2.7.4
    export SPARK_HOME=/home/spark-2.1.2-bin-hadoop2.7
    export PATH=$JAVA_HOME/bin:$SCALA_HOME/bin:$HADOOP_HOME/sbin:$SPARK_HOME/bin:$PATH

source /etc/profile
```
`cp spark-env.sh.template spark-env.sh`
<br>`cp slaves.template  slaves`
```
vi spark-env.sh
    #指定JAVA_HOME位置
    export JAVA_HOME=/home/jdk1.8.0_152
    #指定spark老大Master的IP
    export SPARK_MASTER_IP=192.168.80.20
    #指定spark老大Master的端口
    export SPARK_MASTER_PORT=7077
    #指定可用的CPU内核数量(默认:所有可用，实际使用时没有配置最后这两个参数)
    export SPARK_WORKER_CORES=4
    #作业可使用的内存容量，默认格式为1000m或者2g(默认:所有RAM去掉给操作系统用的1GB)
    export SPARK_WORKER_MEMORY=2g
```
```
vi slaves
    192.168.80.1
    192.168.80.10
    192.168.80.30
    192.168.80.40
```
```
sbin/start-all.sh

or

sbin/start-master.sh -h 192.168.80.20
sbin/start-slave.sh spark://192.168.80.20:7077
```
```
bin/spark-shell  --master spark://192.168.80.20:7077
sc.textFile("hdfs://192.168.80.1:9000/softwares/集群环境搭建.txt").flatMap(_.split(" ")).map((_,1)).reduceByKey(_+_).saveAsTextFile("hdfs://192.168.80.1:9000/output")
```
http://192.168.80.20:8080/
# Sqoop #
`tar -xzvf sqoop-1.99.7-bin-hadoop200.tar.gz`
<br>`mkdir extra`
<br>`cp mysql-connector-java-6.0.5.jar extra/`
```
vi conf/sqoop.properties
    org.apache.sqoop.submission.engine.mapreduce.configuration.directory=/home/hadoop-2.7.4/etc/hadoop

    org.apache.sqoop.security.authentication.type=SIMPLE  
    org.apache.sqoop.security.authentication.handler=org.apache.sqoop.security.authentication.SimpleAuthenticationHandler  
    org.apache.sqoop.security.authentication.anonymous=true 
```
```
vi /home/hadoop-2.7.4/etc/hadoop/core-site.xml
    <property>
      <name>hadoop.proxyuser.root.hosts</name>
      <value>*</value>
    </property>
    <property>
      <name>hadoop.proxyuser.root.groups</name>
      <value>*</value>
    </property>
```
```
bin/sqoop2-tool verify
bin/sqoop2-server start
```
```
#创建 link和job 参考文档：https://yq.aliyun.com/articles/73582
bin/sqoop2-shell
sqoop:000> set server --host localhost --port 12000 --webapp sqoop
sqoop:000> show version --all
sqoop:000> set option --name verbose --value true
sqoop:000> show connector
sqoop:000> create link -c generic-jdbc-connector  ( mysql_company_link)
sqoop:000> create link -c hdfs-connector ( hdfs_gs_company_link)
sqoop:000> create job -f "mysql_company_link" -t "hdfs_gs_company_link"  ( job_gs_company)
sqoop:000> start job -n job_gs_company
```
```
#启动JobHistory服务
/home/hadoop-2.7.4/sbin/mr-jobhistory-daemon.sh start historyserver
```