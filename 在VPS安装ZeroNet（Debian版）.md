1. 通过putty等工具以root用户进入vps
2. 命令行输入 apt-get update
3. 命令行输入 apt-get install tmux
4. 命令行输入 apt-get install msgpack-python python-gevent
5. 命令行输入 wget https://github.com/HelloZeroNet/ZeroNet/archive/master.tar.gz
6. 命令行输入 tar xvpfz master.tar.gz
7. 命令行输入 tmux new -s zeronet
8. 命令行输入 cd ZeroNet-master/plugins
9. 命令行输入 mv disabled-Bootstrapper Bootstrapper
10. 命令行输入 cd ..
11. 命令行输入 vi zeronet.conf
12. 文件内容写入
[global]
fileserver_port = 25008
ui_ip = *
ui_port = port
ui_host = 
 localIP:port
 subdomain.example.com:port
 127.0.0.1:port
 localhost:port
 hostname:port
ui_password = password
13. 保存zeronet.conf并退出编辑模式
14. 命令行输入 python2 zeronet.py
15. 在本地浏览器中打开 http://127.0.0.1:43110/ 
