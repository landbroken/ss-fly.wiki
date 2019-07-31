git clone -b master https://github.com/flyzy2005/ss-fly

ss-fly/ss-fly.sh -i flyzy2005.com 1024

其中flyzy2005.com换成你要设置的密码

修改配置文件：vim /etc/shadowsocks.json
停止服务：ssserver -c /etc/shadowsocks.json -d stop
启动服务：ssserver -c /etc/shadowsocks.json -d start
重启服务：ssserver -c /etc/shadowsocks.json -d restart
卸载：ss-fly/ss-fly.sh -uninstall