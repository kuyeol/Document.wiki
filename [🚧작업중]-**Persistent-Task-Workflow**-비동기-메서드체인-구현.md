
:

![My Sequence Diagram](https://cdn-0.plantuml.com/plantuml/png/rLJTRXez4BttKyoNgur4U00Kel0Lej3c9mBItbIAZ3qiBbvxQtjfwTFNzWQp3k6YDvKQAP9tE3Dppl5uhgsZnZML9F-vDLO8Mx4qL3b2d70IOMHtYgsDLhgny4MRpKhg7p1HfL08S_pUe688Oq5BGoj2A7FQm2Uwsj0xOHqgDAJs3GGJjQyAzq89_MpHJBQet2rLNA81Qg4zvk20-rZJ6TRQ2bztvu4n628PSkQ928Dyn9pGQkwn6B2TpsCM8yPqezmSpLQm28_X-PPbsF7_X6HwuE9gptO066Giz4GvuNP5_Ee1PPlpu8JOKeT96HaEOQg44rIANpGGWuMXob8MpyNyOFGv38SaviLsIVC0QZJMymY10cFJJgTapVxWSpt_0KmVvfFP8lxUCkr1zFzEbncsuzS0AESpB8DeqyQF6cR-TivlskQNKzXpml6z4Xqg1ukJPEGjzPJS5UozFJMfFv4reKLkQIeVPAQX_A2hMgAZIuclObylKsc7O4IvTg1NXzmPkiOe2vsycyQ744HL8HUUezprlwfyVjpQ8EKWB2XFS6KG-oH7N5vS79eK9dP9hcKp5OdfBPg4FqZ7A1qj20LBBwCqkb5ytxxMMX8YjQxXHXlmjTTGe-92bV0waYkZgp3_uFyErgLdCe0glYFEatTT3zAuXFGzyvGSekaZl_3YgDJbPotuLLk9ut6jZE7REMvgxi4BQZVfJi_kfm_JnvVHUFpox4Vqh0VED9WpxHQ9FxmpuCzFuz5YycR0SvPvdTDMCeCU_BZyXimzKRV-H-ry6Yrk_vwTg7Xy-ZT2fQLwSdMsnFzaSoPAdSq91VRBVWyikgHj6EM-kvYwLB8tFWYBfU___GwGo4iiJcwPaPJWaseBhBr9v60Rnj3QLIFzWY7Ng7XJoTy0)

```plantuml
@startuml
!theme vibrant

title Asynchronous Workflow Engine Sequence Diagram

actor KafkaListener
participant MinioUserEventHandler as Handler
participant UserJpaRepository as UserRepo
participant RequiredActionStore as ActionStore
participant MinioAccountService as MinioSvc
participant DB

KafkaListener -> Handler: eventToEntity(event, ack)
activate Handler

== Initialization Transaction (Synchronous) ==
Handler -> UserRepo: persistUser(entity)
activate UserRepo
UserRepo -> DB: INSERT UserEntity, EventLog
UserRepo -> ActionStore: addRegisterAction(entity)
activate ActionStore
ActionStore -> DB: INSERT RequiredAction(s)
deactivate ActionStore
UserRepo --> Handler: persistedEntity
deactivate UserRepo

== Asynchronous Workflow Execution ==
Handler -> Handler: addMinioUserCompletable(entity, ack)
note right of Handler: Returns CompletableFuture immediately.\nKafkaListener thread is now free.
KafkaListener <-- Handler: (return)
deactivate Handler

note over Handler: Workflow executes in background thread pool

loop For each pending action from DB
    Handler -> MinioSvc: minioAddUserCompletableFuture(entity)
    activate MinioSvc
    MinioSvc --> Handler: (CompletableFuture<Void>)
    deactivate MinioSvc
    
    Handler -> ActionStore: updateTask(entity, "MINIO_ADD_USER", true)
    activate ActionStore
    ActionStore -> DB: UPDATE RequiredAction
    deactivate ActionStore
    
    Handler -> MinioSvc: createObjectPathCompletableFuture(entity)
    activate MinioSvc
    MinioSvc --> Handler: (CompletableFuture<Void>)
    deactivate MinioSvc
    
    Handler -> ActionStore: updateTask(entity, "MINIO_ADD_PATH", true)
    activate ActionStore
    ActionStore -> DB: UPDATE RequiredAction
    deactivate ActionStore
end

== Finalization ==
Handler -> UserRepo: updateUser(entity)
activate UserRepo
UserRepo -> DB: UPDATE UserEntity (e.g., set activate=true)
deactivate UserRepo

Handler -> KafkaListener: ack.acknowledge()
note right of Handler: All steps completed successfully.

@enduml
```





