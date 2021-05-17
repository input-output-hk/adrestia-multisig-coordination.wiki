# Notes about the architecture

The system was originally designed with a different set of specs and functionalities that were changed in the `v2`. Now the system has been simplified (there is no public key exchange, no wallet state to be handled) therefore the current implementation, based on PostgreSQL, might not be the best one. The current MCS architecture could rely upon Kafka, RabbitMQ, Zmq or any other pub/sub or queue system.

That being said, it was requested to not to spend too much time when introducing `v2` changes so the original design was kept. Also, it's worth mentioning that the current setup will work just fine for the system requirements and no further changes are needed. In any case, the API is stable enough so the implementation can be evolved while being transparent for all the users.
