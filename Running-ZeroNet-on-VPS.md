Take the Debian for example.
1. enter the vps as root user using putty
2. Run `apt-get update`
3. Run `apt-get install tmux`
4. Run `apt-get install msgpack-python python-gevent`
5. Run `wget https://github.com/HelloZeroNet/ZeroNet/archive/master.tar.gz` 
6. Run `tar xvpfz master.tar.gz` 
7. Run `tmux new -s zeronet` 
8. Run `cd ZeroNet-master/plugins` 
9. Run `mv disabled-Bootstrapper Bootstrapper` （optional）
10. Run `mv disabled-UiPassword UiPassword` 
11. Run `cd ..` 
12. Run `vi zeronet.conf` 
13. write (notice space)（press `i` key）
```
[global]
fileserver_port = 6666
ui_ip = *
ui_port = 8888
ui_host = 
 VPS's IP:8888
 127.0.0.1:8888
 localhost:8888
 zero
ui_password = password
```
14. save zeronet.conf（press `Esc` key，input `:wq` then `enter` key）
15. Run `python2 zeronet.py` 
16. open  http://`VPS's IP`:8888 ，input `password`
17. close your putty
