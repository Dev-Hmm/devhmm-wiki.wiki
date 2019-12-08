# Jenkins 시작/종료


# Jenkins 설치
https://wikidocs.net/16280

```
wget -O /etc/yum.repos.d/jenkins.repo https://pkg.jenkins.io/redhat-stable/jenkins.repo
rpm --import https://pkg.jenkins.io/redhat-stable/jenkins.io.key
yum install jenkins
```
# Jenkins 권한
https://medium.com/fusionqa/how-to-run-jenkins-using-the-root-user-in-linux-centos-79d96749ca5a

# Jenkins 삭제
https://m.blog.naver.com/hip77/221361308025
```
# service jenkins stop

$ /etc/init.d/jenkins stop
$ /etc/rc.d/init.d/jenkins

# Jenkins Uninstall
$ yum remove jenkins

# Jenkins configuration 제거
$ rm /etc/init.d/jenkins
$ rm -rf /var/lib/jenkins
$ rm /etc/yum.repos.d/jenkins.repo

find . -name 'jenkins*'
```