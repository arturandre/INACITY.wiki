# Instructions to dump/load the neo4j database from the docker container

### 1rd - Stop the neo4j container

`docker stop CONTAINER_ID`

### 2nd - Run a temporary container using the volumes from the neo4j one:

`docker run --rm -it --volumes-from CONTAINER_ID neo4j bash`

### 3rd - Inside the container run the following commands:

`cd data`

`neo4j-admin dump --database=graph.db --to=./graphdb2.dump`


# To load it:

### 1st stop the neo4j container

`docker stop CONTAINER_ID`

### 2nd - Run a temporary container using the volumes from the neo4j one:

`docker run --rm -it --volumes-from CONTAINER_ID neo4j bash`

### 3rd - Run the following command (after copying the **graphdb.dump** file into the temporary container)

`neo4j-admin load --from=graphdb.dump --database=graph.db --force`


