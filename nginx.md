### deny IP

方式 1:

直接写在 http 模块内

```
http{
    deny 192.168.1.155;
    deny x.x.x.x;
}
```

方式 2:

创建一个配置文件例如 forbiddenIP.conf, 然后引入

```
forbiddenIP.conf 内容如下:

deny 192.168.1.155;
deny x.x.x.x;
```

```
http{
    include forbiddenIP.conf;
```

最后, 重启 nginx 生效

### 开机启动 (windows)

```
1.右键 nginx.exe, 发送到桌面快捷方式
2.`win + r` 调出shell, 输入 shell:startup, 定位到启动文件夹
3.将快捷方式放入启动文件夹
```

### 磁盘映射

```
server {
    listen       80;
    server_name  design-data.localhost;

    location / {
        root e:/design-data;
    }
}

server {
    listen       80;
    server_name  hands-on.localhost;

    location / {
        root f:/threejs-hands-on;
    }
}
```

### 前后端分离

```
server {
    listen       80;
    server_name  localhost;

    # 前端
    location / {
        proxy_pass   http://127.0.0.1:8001;
    }

    # 后端
    location ^~ /api/ {
        proxy_pass   http://127.0.0.1:8002/;

        # proxy_pass 末尾有/时会忽略 location 中的 api, 即:
        #
        # 有/时: localhost/api/ -> http://127.0.0.1:8002/
        # 无/时: localhost/api/ -> http://127.0.0.1:8002/api/
        #
        # 一般情况加/
    }
}
```

### 中间人攻击

```
C:\Windows\System32\drivers\etc\hosts

127.0.0.1   xxx.com
```

```
    server {
        listen       80;
        server_name  xxx.com;

        # 重定向
        location / {
            proxy_pass  http://182.207.84.6/;

            # 替换请求内容
            # proxy_set_header Accept-Encoding "";
            sub_filter_types *;
            sub_filter 'Welcome' 'Hi, Welcome';
            sub_filter 'em' 'h5';
            # sub_filter_once off;
        }

        # 替换特定js
        location =/a/b.js {
            # 返回 nignx 的 html/a/ 目录下的 b.js
            root   html;

            # 或直接返回内容
            # default_type application/javascript;
            # return 200 'console.log(1)';
        }
    }
```

使用了 HSTS 的站点不适用这种方式

### 已编译好的 nginx 添加新模块

1.查看原先的编译参数

    nginx -V

2.在原来的参数上加上新的模块, 例如: --with-http_ssl_module

    ./configure --prefix=/usr/local/nginx --with-http_ssl_module

3.make (是 make，不要 make install)

    make

4.备份旧 nginx

    cp /usr/local/nginx/sbin/nginx /usr/local/nginx/sbin/nginx.bak

5.复制新 nginx

    cp /usr/local/src/nginx-1.8.1/objs/nginx /usr/local/nginx/sbin/

### 添加到环境变量

修改 /etc/profile 文件，在文件末尾加上如下两行:

    PATH=$PATH:/usr/local/nginx/sbin
    export PATH

最后：执行 source /etc/profile 使其修改生效，执行完可通过 echo \$PATH 命令查看是否添加成功

### 缓存配置 proxy_cache

```
http{
    proxy_cache_path d:/data/ngx_cache/cache1 levels=1:2 keys_zone=cache1:100m inactive=1d max_size=10g;
}

#d:/data/...　　缓存存放路径

#levels=1:2 　　缓存一级目录是 1 个字符，二级目录 2 个字符

#keys_zone=cache1:100m 　　这个 zone 的名字叫 cache1，分配 100m 内存

#inactive=1d 　　缓存的文件一天没被访问就会被删掉

#max_size=10g 　　这个 zone 的硬盘容量为 10g
```

```
location{
    #设置资源缓存的zone
    proxy_cache cache1;

    #强制缓存，忽视后端服务器的 no-cache 等因素
    proxy_ignore_headers X-Accel-Expires Expires Cache-Control Set-Cookie;

    #设置缓存的key
    proxy_cache_key $host$uri$is_args$args;

    #设置状态码为200和304的响应可以进行缓存，并且缓存时间为30分钟　
    proxy_cache_valid 200 304 30m;

    #客户端缓存, 如果在Cache-Control响应头设置了 "max-age" 或者 "s-max-age" 指令，那么 Expires 头会被忽略
    #expires 1d;

    #响应头添加 命中状态
    add_header X-Cache $upstream_cache_status;　　
```

缓存有优先级

实验 1：比较 inactive 和 proxy_cache_valid 的优先级

```
1.设置 inactive 20s , proxy_cache_valid 80s

n 秒后再次访问 | 是否命中

10 　　 hit
50 　　 hit
90 　　 expired

这里可以看出 inactive 并未起作用；

2.设置 inactive 80s , proxy_cache_valid 20s

n 秒后再次访问 | 是否命中

10 　　 hit
30 　　 expired

同样的这里 inactive 没有作用

结论：proxy_cache_valid 优先级高于 inactive
```
