## Notas:

* [V1: HelloWorldWorkflow](https://github.com/Calevin/go_temporal_hello_world/wiki/Notas-de-V1:-HelloWorldWorkflow)

```
go run workerHelloWorld.go workflow.go

go run main.go workflow.go
```

```mermaid
graph TD
  main[main_go_cliente] -->|ExecuteWorkflow| temporal[Temporal Server]
  temporal -->|tarea en cola| worker[worker.go]
  worker -->|ejecuta| workflow[NotificationWorkflow]
  workflow -->|orquesta| send[SendEmail]
  workflow -->|orquesta| log[SaveLog]
  send & log -->|resultado| workflow
  workflow -->|completa| temporal
  temporal -->|responde| main
```

## URLs:
http://localhost:8233/namespaces/default/workflows