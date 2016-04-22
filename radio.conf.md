```
[server]
port = Порт, который будет слушать сервер
name = Имя, на котором будет доступен сервер (используется, например, при редиректах)
listen = Адрес, который будет слушать сервер (127.0.0.1 например). Если не указано - слушает на 0.0.0.0
debug = true или false, определяет запускать сервер в режиме дебага или в режиме продуктива
log = Путь к логфайлу

[ssl]
enable = true или false, говорит о необходимости использования ssl
key =  Путь к ключу (filename.key)
cert = Путь к сертификату (filename.srt)

[google]
key = Google OAuth client key
secret = Google OAuth client secret

[youtube]
apikey = ключ для доступа к api YouTube

[admin]
userid = список айдишников администраторов (через пробел)
```