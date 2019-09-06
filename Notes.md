* Default mariadb password is 123
* character_set_server and collation_server need to be set with following commands:

`MariaDB [(none)]> SET character_set_server = 'utf8mb4';`
`Query OK, 0 rows affected (0.001 sec)`

`MariaDB [(none)]> SET collation_server = 'utf8mb4_unicode_ci';`
`Query OK, 0 rows affected (0.000 sec)`

`MariaDB [(none)]> SET GLOBAL character_set_server = 'utf8mb4';`
`Query OK, 0 rows affected (0.000 sec)`

`MariaDB [(none)]> SET GLOBAL collation_server = 'utf8mb4_unicode_ci';`
`Query OK, 0 rows affected (0.000 sec)`

to do this, enter the mariadb container:

`docker exec -it [CONTAINER ID] bash`

To find container ID:
`docker ps`

Once the container is open, open mariadb with the command: mysql -u root -p
