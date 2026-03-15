# SQLi in springboot-admin-master

path:\src\main\resources\mapper\sys\SysLogDao.xml

The `SysLogDao.xml` mapping file contains unsafe SQL statements.：order by

sink：${sidx} ${order}

![image-20250412235354798](img/image-20250412235354798.png)

source：params

![image-20250412235532341](img/image-20250412235532341.png)

prove:

sidx=1

![image-20250412235614948](img/image-20250412235614948.png)

sidx=SLEEP(5)

![image-20250412235306552](img/image-20250412235306552.png)

Delayed injection success.