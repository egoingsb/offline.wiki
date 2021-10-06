## 회원가입
* [AWS](https://aws.amazon.com/)
* [Airtable](https://airtable.com)

## 설치 
* [Visual Studio Code](https://code.visualstudio.com/)
* [MySQL Workbench](https://dev.mysql.com/downloads/workbench/)
* [python](https://www.python.org/)

## sql
```sql
CREATE DATABASE `topics`;
CREATE TABLE `author` (
  `id` int NOT NULL AUTO_INCREMENT,
  `name` varchar(45) NOT NULL,
  `profile` varchar(145) DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB;

CREATE TABLE `topic` (
  `id` int NOT NULL AUTO_INCREMENT,
  `title` varchar(45) NOT NULL,
  `body` text,
  `author_id` int DEFAULT NULL,
  PRIMARY KEY (`id`)
) ENGINE=InnoDB;


```


## read.py
```python3
import pymysql.cursors

connection = pymysql.connect(host='database-1.cdbrt00yi2pz.ap-northeast-2.rds.amazonaws.com',
                             user='admin',
                             password='11111111',
                             database='topics',
                             cursorclass=pymysql.cursors.DictCursor)

cursor = connection.cursor()
sql = "SELECT * FROM topics"
cursor.execute(sql)
rows = cursor.fetchall()

for row in rows:
    print(str(row['id'])+', '+row['title']+', '+row['body'])
```

## create.py
```python3
import pymysql.cursors

connection = pymysql.connect(host='database-1.cdbrt00yi2pz.ap-northeast-2.rds.amazonaws.com',
                             user='admin',
                             password='11111111',
                             database='topics',
                             cursorclass=pymysql.cursors.DictCursor)

title = input('title : ')
body = input('body : ')

cursor = connection.cursor()
sql = "INSERT INTO topics (title, body) VALUES(%s, %s)"
cursor.execute(sql, (title, body))
connection.commit()

```

## WEB App
[source](https://github.com/egoingsb/offline/blob/2bd2686f92fbe665ce222e2dccbda7bc53407182/flask/app.mysql.py)