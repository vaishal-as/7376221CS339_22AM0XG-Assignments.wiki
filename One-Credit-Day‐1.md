# Install Docker Desktop

![Screenshot 2024-08-12 140742](https://github.com/user-attachments/assets/90f6e8ae-7f03-4984-870e-93321f90c59b)

# Introduction To Basic Commands In Docker

- To See about the Docker CLI commands

```
docker info
```

![Screenshot 2024-08-12 141414](https://github.com/user-attachments/assets/ef22473c-802f-4880-ad0b-545778e56847)
---
- To See Docker Installed version

```
docker version
```

![Screenshot 2024-08-12 141505](https://github.com/user-attachments/assets/68ad919e-f454-4683-b5c2-a0fb5b3e4568)
---
```
docker --help
```

![Screenshot 2024-08-12 141550](https://github.com/user-attachments/assets/cf89488e-25d3-42f7-82f2-44a537a4fd08)
---
- To Login to Docker Desktop

```
docker login
```

![Screenshot 2024-08-12 142239](https://github.com/user-attachments/assets/0cd7d102-52c2-4bc0-8c73-2e8cfa37a045)
---
- To search a docker image

```
docker search <image name>
```

![Screenshot 2024-08-12 143613](https://github.com/user-attachments/assets/12ccd8c2-7122-412b-a96b-52f38f98a56b)
---
- To Pull a image

```
docker pull <image-name>
```

![Screenshot 2024-08-12 144501](https://github.com/user-attachments/assets/b46e048d-d032-4263-bcac-ae6e20f1d02c)
---
- To view the Pulled Images

```
docker images
```

![Screenshot 2024-08-12 144527](https://github.com/user-attachments/assets/30a4ca3a-880d-433a-8d30-c4e3e2f52e6b)
---

- To Delete a docker image

```
docker rmi <image name>
```

![Screenshot 2024-08-13 092409](https://github.com/user-attachments/assets/d6ac3ffb-f010-48bf-8cbc-e8e818eb422f)
---
- To run the pulled images

```
docker run -itd <image-name>
```

![Screenshot 2024-08-12 144632](https://github.com/user-attachments/assets/41becd51-fd9c-4ec7-91fa-1c6b2f4b7c1d)
---
- To List the containers running in our machine

```
docker ps
```

![Screenshot 2024-08-12 144832](https://github.com/user-attachments/assets/7438d918-563a-4d0f-89c0-d549d103b8e4)
---
- To Stop running a container

```
docker stop <Container-ID>
```

![Screenshot 2024-08-12 144931](https://github.com/user-attachments/assets/d2fdc310-4a58-4585-ab9f-3b5343d2a965)
---
- To restart the container 

```
docker restart <Container-ID>
```

![Screenshot 2024-08-12 145031](https://github.com/user-attachments/assets/ace4ec49-507b-4c52-9fb0-90694aaaccd8)
---
- To see the logs of a container

```
docker logs <Container-ID>
```

![Screenshot 2024-08-12 145208](https://github.com/user-attachments/assets/2fb35850-7e69-4733-872e-824a48dadd04)
---
- To start a container

```
docker start <Container-ID>
```

![Screenshot 2024-08-12 145456](https://github.com/user-attachments/assets/f9955419-b49f-49c4-99fa-78d5388ef431)
---
- To Remove Container

```
docker rm <container-id>
```
![Screenshot 2024-08-12 152053](https://github.com/user-attachments/assets/c8ad9a9e-fab2-4b4f-82a5-839f4ba5e906)
---
- To Port map a docker container to run in our localhost port <Any port number>

```
docker run -itd -p 7000:80 nginx
```

![Screenshot 2024-08-12 150740](https://github.com/user-attachments/assets/89f1304e-5c99-43b2-9306-378b8fea3009)

![Screenshot 2024-08-12 150905](https://github.com/user-attachments/assets/a5540711-8871-4a0a-8ef9-c7b1fd6da957)
---

- To Inspect a docker image

```
docker inspect <image name>
```

![Screenshot 2024-08-13 092640](https://github.com/user-attachments/assets/d9ab4600-3da6-48b6-b7b1-e29b083b54fe)
---

- To save a image as tar file

```
docker save -o <tar file name> <image name>
```

![Screenshot 2024-08-13 093223](https://github.com/user-attachments/assets/20c5769f-87b2-4433-b2a7-7db5431414fc)
---

- To Unzip or To load a Unziped File

```
docker load -i <Tar file name>
```

![Screenshot 2024-08-13 093608](https://github.com/user-attachments/assets/a4b05e67-1c8d-4f09-9bc0-ef6bdc4eb096)
---

- To execute a container

```
docker exec -it <Container-ID> /bin/bash
```

![Screenshot 2024-08-13 094212](https://github.com/user-attachments/assets/b3cabd5e-b106-4011-9fc3-9d4c5ecd2973)
---

- To rename a Docker container

```
docker rename <old_name> <new_name>
```

![Screenshot 2024-08-13 094505](https://github.com/user-attachments/assets/3bb10e55-af98-4401-a62f-6df3ca314d0a)
---

- To View the history of a image

```
docker history <image name>
```

![Screenshot 2024-08-13 094641](https://github.com/user-attachments/assets/d07118f5-a6a0-43a6-9318-49d6b25a8e2b)
---

- To remove unwanted files

```
docker system prune
```

![Screenshot 2024-08-13 095040](https://github.com/user-attachments/assets/9c88064a-1507-4b3a-b6c7-c2a3c6afa88a)
---

- To Logout From Docker

```
docker logout
```

![Screenshot 2024-08-13 095446](https://github.com/user-attachments/assets/5e1ada49-485b-4b56-9061-dcb53227b3be)
---

- To Push a image to docker hub

```
docker push <image name>
```

![Screenshot 2024-08-13 100154](https://github.com/user-attachments/assets/578c81a7-fe9f-4551-b728-c2621d92167d)
---
# Writing a Simple FastAPI code in Python And Creating a Docker image

### Written A Sample Python Hello World Program using Fastapi 

![Screenshot 2024-08-12 153846](https://github.com/user-attachments/assets/4d67b76f-2113-4b1c-ba52-11b50efd91da)

![Screenshot 2024-08-12 154214](https://github.com/user-attachments/assets/4136a301-e922-4473-876b-c192a8bd1db8)

![Screenshot 2024-08-12 154314](https://github.com/user-attachments/assets/1665f159-f896-4d27-a8cb-ab2b27372258)

![Screenshot 2024-08-12 154334](https://github.com/user-attachments/assets/e5117efe-7f79-4e5b-af69-03acd6a49c58)
---
### Writing the docker file for the Python Program

![Screenshot 2024-08-12 204537](https://github.com/user-attachments/assets/762bccbd-1b91-4701-9b5a-e6304f80aedb)
---
### Building the Docker File

![Screenshot 2024-08-12 204658](https://github.com/user-attachments/assets/c2c71cb2-a5ab-41e1-a429-93a61e90cccc)
---
### Running the Docker image

![Screenshot 2024-08-12 204743](https://github.com/user-attachments/assets/654bf32a-ef87-405e-874a-b16a938f8adf)

- Open the Browser and Type 'localhost:<port number>' type the port number you specified during docker run command

![Screenshot 2024-08-12 204938](https://github.com/user-attachments/assets/b991848c-e805-4e27-85b7-e5446a355429)

![Screenshot 2024-08-12 205016](https://github.com/user-attachments/assets/ae880fa1-248d-43e7-924f-aed014242066)
---

## I have Pulled the image of Logesh G (7376222CB128)

![Screenshot 2024-08-13 102223](https://github.com/user-attachments/assets/9b3aecb4-f0f0-44cf-9fed-bb0107d9608d)

![Screenshot 2024-08-13 102309](https://github.com/user-attachments/assets/c2e88792-479e-4266-b7d7-3947d6f760d4)

![Screenshot 2024-08-13 102321](https://github.com/user-attachments/assets/2e13f3fc-b6f4-4b71-8362-27f152673d0e)

---

## Docker Compose

- To check the version of docker compose

```
docker compose version
```

![Screenshot 2024-08-13 144256](https://github.com/user-attachments/assets/c21fb2db-6426-41ac-9968-f0187a3a9c78)

---

- Docker Compose File

![Screenshot 2024-08-13 144352](https://github.com/user-attachments/assets/3066e6b7-93ae-4392-800e-f2fa1520f99e)
---

- To create the container using Compose

```
docker compose up
```

![Screenshot 2024-08-13 144438](https://github.com/user-attachments/assets/c801accb-07c4-4457-8a5f-a42dd6313b78)

![Screenshot 2024-08-13 144548](https://github.com/user-attachments/assets/8de6cef5-4db1-49d9-86e9-9336f0f3a149)
---

- To create the container using compose using -d

`-d -> to run in background`

![Screenshot 2024-08-13 144748](https://github.com/user-attachments/assets/1d269ebb-7998-424d-96f1-1f9aaada79c4)
---

- To see the container using ps

```
docker compose ps
```

![Screenshot 2024-08-13 145052](https://github.com/user-attachments/assets/a6c7cc36-4875-408b-ab0a-30b57b60cff1)
---

- To stop the running container 

```
docker compose stop
```

![Screenshot 2024-08-13 145231](https://github.com/user-attachments/assets/b9fac06d-a56c-412a-8689-681f7cd5250a)
---

- To restart the stopped container 

```
docker compose restart
```

![Screenshot 2024-08-13 145356](https://github.com/user-attachments/assets/8b993446-5544-43c7-8714-e1de6b585a8d)
---

- To see the log of the containers created using the compose

```
docker compose logs
```

![Screenshot 2024-08-13 145613](https://github.com/user-attachments/assets/42be579d-a9b0-4262-9c2f-af2d74f14bd2)
---

- To stop and remove the created using compose

```
docker compose down
```

![Screenshot 2024-08-13 150136](https://github.com/user-attachments/assets/52f6c8cf-0e0b-41db-8195-ba39a590a97f)
---

# To Create a Classification Algorithm in Python

![Screenshot 2024-08-13 155000](https://github.com/user-attachments/assets/a2f71e64-f459-40d6-bcf3-3563478e078c)

![Screenshot 2024-08-13 155119](https://github.com/user-attachments/assets/6563f084-e4e1-440d-93d8-15241a0cdcc1)
---

## To Write A docker file

![Screenshot 2024-08-13 155250](https://github.com/user-attachments/assets/0cb0abd9-3911-49a2-9fe2-82c970f775ce)
---

## To Build the docker file

![Screenshot 2024-08-13 155611](https://github.com/user-attachments/assets/2349ddea-dc64-4030-8a9d-d639f17f7764)
---

## To run the created images

![Screenshot 2024-08-13 155711](https://github.com/user-attachments/assets/479d5c1f-7a60-4663-a5c4-b6ce44054205)
---

## To Log the Runed container

![Screenshot 2024-08-13 155822](https://github.com/user-attachments/assets/8f45c34a-c686-43b0-8167-4b8987e23714)
---