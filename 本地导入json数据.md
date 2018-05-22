看了好多的错误方法,最后自己测试通过了.方法如下:
mongoimport  -u root -p pwd --authenticationDatabase admin --db analyzer --collection apps /root/tools/apps.json
