mysqld_safe  --defaults-file=/data/mysql/gs/my.cnf &

mysqladmin -uroot -h127.0.0.1 -P3307 -p shutdown

docker run --name mysql-node3307  -p 3307:3306 -v /opt/software/mysql3307/data:/var/lib/mysql -v /opt/software/mysql3307/conf/mysqld.cnf:/etc/mysql/mysql.conf.d/mysqld.cnf -e MYSQL_ROOT_PASSWORD=123456 -d mysql:5.7