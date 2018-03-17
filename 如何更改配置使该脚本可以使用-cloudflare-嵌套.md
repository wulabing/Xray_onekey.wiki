* 在浏览本教程前 请简单掌握 vim/nano 等 linux 文本编辑器 的使用方法（一种即可）
1. 首先你需要在 cloudflare 中开启 websocket 转发，并且开启 SSL、开启HSTS、开启 Always use HTTPS 将 SSL部分，重定向部分/HSTS部分全部交由 cloudflare 接管
2. 使用编辑器 打开文件 ` /etc/nginx/conf.d/v2ray.conf `（也可以备份一份到root文件夹 改错了或者是需要恢复的时候复制回来 `cp /etc/nginx/conf.d/v2ray.conf /root`）
3. 删除以下内容
```
        ssl on;
        ssl_certificate       /etc/v2ray/v2ray.crt;
        ssl_certificate_key   /etc/v2ray/v2ray.key;
        ssl_protocols         TLSv1 TLSv1.1 TLSv1.2;
        ssl_ciphers           HIGH:!aNULL:!MD5;
```
4. 删除以下内容
```
    server {
        listen 80;
        server_name xxx;
        return 301 xxx;
    }
```
5. 修改以下内容

`listen 443 ssl;`
为
`listen 80;`

6. 保存 并重启nginx `systemctl restart nginx`

7. 查看nginx状态 看看是否启动成功 `systemctl status nginx` 如果启动成功说明配置修改无误，否则请自行排错

这时就可以配合 cloudflare 嵌套使用了
