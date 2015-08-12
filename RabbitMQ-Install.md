# How to install RabbitMQ

## OpenSUSE

Run everything as sudo.

### Install

```zypper in rabbitmq-server rabbitmq-server-plugins```

### Enable Plugins

```rabbitmq-plugins enable rabbitmq_management```

### Start/Stop/Restart

```systemctl restart rabbitmq-server.service```

### Enable MQTT

```rabbitmq-plugins enable rabbitmq_mqtt```

### Access

[http://localhost:15672/](http://localhost:15672/) and login as guest/guest.

## Ubuntu

### Install

`apt-get install rabbitmq-server`

### Enable plugin

`rabbitmq-plugins enable rabbitmq_management`

### Start/Stop/Restart

`service rabbitmq-server restart`

### Enable MQTT

`rabbitmq-plugins enable rabbitmq_mqtt`

### Access

[http://localhost:15672/](http://localhost:15672/) and login as guest/guest.