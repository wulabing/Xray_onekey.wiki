* ## 本 wiki 等待更多实际测试结果反馈
* 在浏览本教程前 请简单掌握 vim/nano 等 linux 文本编辑器 的使用方法（一种即可）

1. 首先你需要在 cloudflare 开启 SSL（Full/Full(Strict)）
2. 使用编辑器 打开文件 ` /etc/nginx/conf.d/v2ray.conf `（也可以备份一份到root文件夹 改错了或者是需要恢复的时候复制回来 `cp /etc/nginx/conf.d/v2ray.conf /root`）
3. 删除以下内容
```
    server {
        listen 80;
        server_name xxx;
        return 301 xxx;
    }
```

4. 保存 并重启nginx `systemctl restart nginx`

5. 查看nginx状态 看看是否启动成功 `systemctl status nginx` 如果启动成功说明配置修改无误，否则请自行排错

这时就应该可以配合 cloudflare 嵌套使用了
