使用 Nginx + Django+UWSGI 部署机器时，一直出现 Debugging Apache/Django/WSGI Bad Bad Request (400) 错误
最后发现问题是 Django的settings配置问题：
```
ALLOWED_HOSTS = [
   '自己服务器的ip' #这里修改为自己的服务器ip
]
```