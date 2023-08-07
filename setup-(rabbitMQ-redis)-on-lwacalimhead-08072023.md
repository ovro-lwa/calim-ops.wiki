# rabbitmq
using the codesmith mirror
```
## primary RabbitMQ signing key
rpm --import https://github.com/rabbitmq/signing-keys/releases/download/2.0/rabbitmq-release-signing-key.asc
## modern Erlang repository
rpm --import 'https://dl.cloudsmith.io/public/rabbitmq/rabbitmq-erlang/gpg.E495BB49CC4BBE5B.key'
## RabbitMQ server repository
rpm --import 'https://dl.cloudsmith.io/public/rabbitmq/rabbitmq-server/gpg.9F4587F226208342.key'
```

Added `/etc/yum.repos.d/rabbitmq.repo`. 

And then
```
sudo systemctl enable rabbitmq-server
sudo systemctl start rabbitmq-server
```

# redis
Added `/etc/yum.repos.d/redis.repo`. 

Then

```
sudo dnf remove redis
sudo dnf install redis-stack-server
```

Then
```
sudo systemctl enable redis-stack-server
sudo systemctl start redis-stack-server
```