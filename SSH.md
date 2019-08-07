# Access to Lightsail
* download private key
* configure xshell

# Access to Git
* add public key into Github
* ssh_config
```
# lightsail_path: /etc/ssh/ssh_config

Host github.com
        User git
        IdentityFile ~/.ssh/id_rsa
```
* [Testing-your-ssh-connection](https://help.github.com/en/articles/testing-your-ssh-connection)
```
[centos@XXXX ~]$ ssh -T git@github.com
Hi Dev-Hmm! You've successfully authenticated, but GitHub does not provide shell access.

[centos@XXXX ~]$ ssh -vT git@github.com
```