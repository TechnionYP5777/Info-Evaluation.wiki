Steps to install MySQL server:
run the following commands:

sudo apt-get update

sudo apt-get install mysql-server

sudo mysql_secure_installation

- choose "mysqlpass" for password

you can check your version of MySQL by running: mysql --version 

* connect to the MySQL DB by running: mysql -u root -p

* to run a sql script run: source <path_to_file>.sql 