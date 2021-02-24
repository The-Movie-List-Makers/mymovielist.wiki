1. Install MySQL.

2. Run MySQL using the mysql executable in the bin folder: ./mysql -u root -p

3. Create movies.txt file where each line corresponds to a movie entry and each column is separated by a tab and listed in the same order as the movie table. 

4. Add line "secure-file-priv = """ to my.cnf file under mysql folder. 

5. Enter following commands in the MySQL shell.

   "set global local_infile = 'ON';

   "create database movielist;"

   "use movielist;"

   "create table movies (movieid VARCHAR(20), type VARCHAR(5), name VARCHAR(20), releasedate DATE, duration SMALLINT, filmrating VARCHAR(5));"
   
    "create table movies (id MEDIUMINT NOT NULL AUTO_INCREMENT, type VARCHAR(5), name VARCHAR(20), releasedate DATE, duration SMALLINT, filmrating VARCHAR(5), PRIMARY KEY (id));"

   "LOAD DATA LOCAL INFILE 'path to movies.txt file' INTO TABLE movies;

6. Add mysql connector to dependencies in pom.xml:
    "<dependency>
        <groupId>mysql</groupId>
        <artifactId>mysql-connector-java</artifactId>
        <version>8.0.23</version>
     </dependency>"
