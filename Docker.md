## Running with docker run
### AJAN Service
Quick startup:
`docker run -d --name ajan-service -p 8080:8080 -p 8090:8090 aantakli/ajan-service:latest`

Additionally you can specify where logfiles will be stored with `-v /path/to/localstorage:ajan/`
### AJAN Editor
Quick startup:
`docker run -d --name ajan-editor -p 4200:4200 aantakli/ajan-editor:latest`
 
## Running with docker-compose
```dockerfile
version: "2"
services:
  ajan_service:
    image: aantakli/ajan-service:latest
    ports:
      - 8080:8080
      - 8090:8090
    container_name: ajan-service
    environment:
      - url=http://192.168.10.29:8090/rdf4j
      - repoURL=http://localhost:8090/rdf4j/repositories/
    volumes:
      - ./ajan-service/data:/ajan
  ajan_editor:
    image: aantakli/ajan-editor:latest
    ports:
      - 4200:4200
    container_name: ajan-editor
    depends_on:
      - "ajan_service"
```