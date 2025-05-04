## Notas:

* [V1: HelloWorldWorkflow](https://github.com/Calevin/go_temporal_hello_world/wiki/Notas-de-V1:-HelloWorldWorkflow)

* [V2: NotificationWorkflow & Activities](https://github.com/Calevin/go_temporal_hello_world/wiki/Notas-de-V2:-Added-NotificationWorkflow-&-Activities)

```
go run workerHelloWorld.go workflowHelloWorld.go

go run workerNotification.go workflowNotificacion.go activities.go

go run main.go workflowHelloWorld.go workflowNotificacion.go activities.go
```

## URLs:
http://localhost:8233/namespaces/default/workflows