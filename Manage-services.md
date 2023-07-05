
For the developer, they may want to stop/start the services (rabbitmq/postgresql).

## Postgresql

```
mamba run -n aiida-core-services pg_ctl -w -D /home/jovyan/.postgresql stop
mamba run -n aiida-core-services pg_ctl -w -D /home/jovyan/.postgresql start
mamba run -n aiida-core-services pg_ctl -w -D /home/jovyan/.postgresql status
```

