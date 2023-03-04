This will install scoop in Windows

Set-ExecutionPolicy RemoteSigned -Scope CurrentUser

Invoke-Expression "& {$(Invoke-RestMethod get.scoop.sh)} -RunAsAdmin"

===============================================================================
Kdash:
scoop bucket add kdash-bucket https://github.com/kdash-rs/scoop-kdash

scoop install kdash
scoop install k9s

![image](https://user-images.githubusercontent.com/6567692/222922009-20a201d6-6c6a-40e3-a610-ec0724c1882d.png)
