# TODO::
- Edit config structure
- Describe how main classes handle connection
- Write how request handle

# Config structure

Config is the mirror of nginx config file.
nginx config file contains some contexts.
Examples:
event context:
```
event {...}
```

server context:
```
server {...}
```

main context, doesn't related to any open context:
```
user www www;
worker_processes 2;

error_log /var/log/nginx-error.log info;
```

So our config class represent main context.
Config file contains main context's directives and three arrays(vectors) of event's contexts, http's contexts, and server's contexts not related to http

TODO:: add description for event, http, server, location contexts