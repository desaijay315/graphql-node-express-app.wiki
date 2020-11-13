# Install Redis Server using Docker

Create a redis container

`docker run --name redis-container -d redis`

### Run Redis and execute the redis-cli command inside the container. This will start the interactive shell command-line interpreter

`docker exec -it redis-container sh`

### Type the command redis-cli to enter into the Redis command-line interface

`> redis-cli`


`127.0.0.1:6379> set newkey hello`

`OK`

`127.0.0.1:6379> get newkey`

`"hello"`



***


You are now ready to use redis with your applications