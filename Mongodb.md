# connect to remote mongodb server
https://ianlondon.github.io/blog/mongodb-auth/
```
sudo vim /etc/mongod.conf

net:
  port: 27017
#  bindIp: 0.0.0.0 <- comment out this line

security:
  authorization: 'enabled'

sudo service mongod restart
```