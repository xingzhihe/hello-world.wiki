mysqld_safe  --defaults-file=/data/mysql/gs/my.cnf &

mysqladmin -uroot -h127.0.0.1 -P3307 -p shutdown