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
&nbsp;&nbsp;jdk-8u152-linux-x64.tar.gz &nbsp;&nbsp;http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html
# JDK、SCALA #

# HADOOP #

# SPARK #