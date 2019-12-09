# Jenkins 시작/종료
```
sudo service jenkins start
sudo service jenkins stop
```

# Jenkins 설치
https://wikidocs.net/16280

```
sudo wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
sudo rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
sudo yum install jenkins
```
# Jenkins 권한
https://medium.com/fusionqa/how-to-run-jenkins-using-the-root-user-in-linux-centos-79d96749ca5a

# Jenkins 삭제
https://m.blog.naver.com/hip77/221361308025
```
# service jenkins stop
sudo /etc/init.d/jenkins stop
sudo /etc/rc.d/init.d/jenkins stop

# Jenkins Uninstall
sudo yum remove jenkins

# Jenkins configuration 제거
sudo rm /etc/init.d/jenkins
sudo rm -rf /var/lib/jenkins
sudo rm /etc/yum.repos.d/jenkins.repo

find . -name 'jenkins*'
```