NGINX搭建SSL加密矿池中转-E池 鱼池币印币安欧易蚂蚁-最强悍中转软件
开源，性能优异
可转发，可加SSL -- 利用反代功能
大算力可做负载均衡分配到不同机器上面
修改连接数    ulimit -n
vim /etc/security/limits.conf
添加一行 root soft nofile 102400
reboot
apt install nginx-full  -y
修改文件
/etc/nginx/nginx.conf
worker_connections 10240;
systemctl restart nginx      # 重启nginx
systemctl status nginx       # 查看运行情况
netstat -antpl | grep nginx   # 看端口对不对
ufw disable   # 关闭防火墙   后台 





直接转发
stream {
    # E池转发 - 矿工之家minerhome.org制作
     server {        
        listen 5555;
        proxy_pass asia2.ethermine.org:5555;  
    }
     server {        
        listen 14444;
        proxy_pass asia2.ethermine.org:14444;     
    }
}
为鱼池加SSL
stream {
    server {        # 鱼池TCP  矿工之家minerhome.org制作
        listen 6688;
        proxy_pass  eth.f2pool.com:6688;
}
    server {        # 鱼池 加密ssl  15555 -- 6688
        listen 15555 ssl;
        proxy_pass  eth.f2pool.com:6688;
        ssl_certificate      /DATA/cert/minerhome.org.pem;
        ssl_certificate_key  /DATA/cert/minerhome.org.key;
}
}


======================================================
矿工之家  https://minerhome.org   QQ群:   171763813
ETH,ETC,BTC中转地址请上网站查看 https://minerhome.org
如果视频对你有帮助，欢迎打赏
ETH:0xab47ef096164cD35430e78F22fe837F10592c214
MATIC:0xab47ef096164cD35430e78F22fe837F10592c214
======================================================
国外服务器购买链接
通过这里的链接购买服务器将有机会获得免费技术指导。
腾讯云 
https://curl.qcloud.com/h6HdFZIV
阿里云 
https://www.aliyun.com/daily-act/ecs/...
阿里国际
https://www.alibabacloud.com/referral...
搬瓦工
https://bandwagonhost.com/aff.php?aff...
VULTR服务器（学习，测试）
https://www.vultr.com/?ref=9042447

欧易注册链接: https://www.okexa.com/join/8733654
币安注册链接: https://accounts.binance.com/zh-CN/re...
======================================================
高防中转矿池 高强度加密/流量混淆 无需梯子
(ETH BTC ETC ERGO LTC)




E池   stratum+ssl://e.ethsvip.org:12510
鱼池  stratum+ssl://f2.ethsvip.org:12520
币印  stratum+ssl://p.ethsvip.org:12530
凤池  stratum+ssl://f.ethsvip.org:12540
欧易  stratum+ssl://ok.ethsvip.org:12550
币安  stratum+ssl://b.ethsvip.org:12560
蚂蚁  stratum+ssl://ma.ethsvip.org:12570
HIVE池 stratum+ssl://h.ethsvip.org:12580
2miners stratum+ssl://m.ethsvip.org:12590
独角兽 stratum+ssl://6.ethsvip.org:12600








其它各个矿池中转地址请上矿工之家网站查阅  https://minerhome.org

矿机加密SSL设置方法 
图文 https://minerhome.org/?page_id=79
视频 https://www.youtube.com/playlist?list...
================================================================