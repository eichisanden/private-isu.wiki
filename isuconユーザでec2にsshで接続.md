```ssh
sudo su - isucon
chmod 700 .ssh
touch .ssh/authorized_keys
chmod 600 .ssh/authorized_keys
# 自分の公開鍵の内容を.ssh/authorized_keysに追記
```

.ssh/configに追記しておく便利

```
Host private-isu
    HostName ec2-xx-xx-xx-xx.ap-northeast-1.compute.amazonaws.com
    User isucon
    IdentityFile ~/.ssh/id_ed25519
```