# Gowtham Palaniappan - 231001049 - DevOps Capstone Project
## Project directory setup
1. Create devops-capstone project root directory
 ```bash
mkdir devops-capstone
```
2. Initialize the root folder
 ```bash
git init
git branch -M main
git remote add origin https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan.git
```
  <img width="1278" height="365" alt="image" src="https://github.com/user-attachments/assets/9939ed48-fb7b-434a-87d9-fe5f4b85e249" />

3. Create app.py and requirements.txt
   ```bash
   vim app.py
   vim requirements.txt
   ```
   app.py
<img width="637" height="353" alt="image" src="https://github.com/user-attachments/assets/0a9af81b-e97f-45c5-bd83-ed7bf3b406ee" />


requirements.txt

<img width="76" height="41" alt="image" src="https://github.com/user-attachments/assets/1ecb1bd1-78f5-42b1-8a21-57ec02417b18" />

## Question 1: Jira
Created a Scrum project named "Hello DevOps" and an epic named "Deploy Python hello app" and six stories based on Docker image creation, Docker volume and network, Docker compose, Kubernetes, Ansible, Jenkins. Created a sprint and added the stories to it and started the sprint.

Backlogs
<img width="1088" height="359" alt="image" src="https://github.com/user-attachments/assets/cdff2c5b-ab6a-463e-9d54-126264986789" />
Active board at the start
<img width="1582" height="875" alt="image" src="https://github.com/user-attachments/assets/357dcdd5-9f9b-44c7-9d49-a83968745799" />
Active board at the end
<img width="1582" height="875" alt="image" src="https://github.com/user-attachments/assets/2b66e0af-f969-4695-b584-a961de4ef46d" />

##  Question 2: Docker basics
1. To view Docker version and system information
   ```bash
   docker --version
   docker info
   ```
2. Running nginx container in the background named web-test on host port 8081
   ```bash
   docker run -d --name web-test -p 8081:80 nginx
   ```
3. Listing containers, viewing logs, opening a shell and inspect its IP address
   ```bash
   docker ps
   docker ps -a
   docker logs web-test
   docker exec -it web-test sh
   # hostname -i
   # exit
   ```
4. To start, restart and remove the container
   ```bash
   docker stop web-test
   docker restart web-test
   docker rm -f web-test
   ```
   <img width="784" height="975" alt="image" src="https://github.com/user-attachments/assets/c3e25342-a7a0-4bd3-bdf5-4436da236187" />

   <img width="687" height="989" alt="image" src="https://github.com/user-attachments/assets/96057461-55e5-40f9-90a1-b566afa6b763" />

<img width="1897" height="823" alt="image" src="https://github.com/user-attachments/assets/a2db47c6-721f-4be0-a98a-de4480093bed" />

<img width="874" height="801" alt="image" src="https://github.com/user-attachments/assets/7f834913-b14e-4988-b626-20df93896a74" />

5. Docker image is a read-only template that contains application code, libraries and configurations.
   Docker container is a running instance of a docker image. It provides an isolated environment to run the application.

## Question 3: Docker pull
1.  To Pull python:3.12-slim and nginx:alpine
   ```bash
   docker pull python:3.12-slim
   docker pull nginx:alpine
   ```
 2. To Pull python:3.12 and comapre sizes
   ```bash
   docker pull python:3.12
   docker images
   ```
 3. To Display digest and pull the image using its digest
   ```bash
    docker images --digests
    docker pull python@sha256:df5f432ededef71dda688441d1e57f631
   ```
  4. latest tag is risky in production because it doesn't always point to the newest latest version. It can suddenly point to a newly released image which contains untested code causing production to break.

<img width="742" height="576" alt="image" src="https://github.com/user-attachments/assets/037bdc4b-69f9-4b2c-833d-77dd7143dbee" />

<img width="945" height="594" alt="image" src="https://github.com/user-attachments/assets/6a256e9b-737f-41ab-9e21-ac13028bf204" />
- python:3.12 has a size of 431mb and python:3.12-slim has a size of 45.5mb



<img width="1429" height="671" alt="image" src="https://github.com/user-attachments/assets/3bcb17a0-66ae-4f44-97f6-7ca9fe1ac369" />

## Question 4: Docker image
1. Create a Dockerfile
   ```bash
   vim Dockerfile
   ```
   <img width="360" height="217" alt="image" src="https://github.com/user-attachments/assets/270f67b4-51da-42c1-9e35-a3d59f2b60d6" />
2. Create a .dockerignore file
    ```bash
   vim .dockerignore
   ```
   <img width="115" height="97" alt="image" src="https://github.com/user-attachments/assets/f48749c2-be1b-44af-b46d-ab7ae58f9a52" />
3. To build hello-app:v1 image
    ```bash
   docker build -t hello-app:v1 .
   ```
4. To run a container using the image on port 5000 and testing it with curl
    ```bash
   docker run -d --name hello-v1 -p 5000:5000 hello-app:v1
   curl http://localhost:5000
   ```
5. To build hello-app:v2 image
    ```bash
   docker build -t hello-app:v2 .
   ```
6. To tag and push the image to Docker hub
   ```bash
   docker login
   docker tag hello-app:v2 gowthampalaniappan/hello-app:v2
   docker push gowthampalaniappan/hello-app:v2
   ```
## Docker hub link: https://hub.docker.com/r/gowthampalaniappan/hello-app

   <img width="920" height="591" alt="image" src="https://github.com/user-attachments/assets/353f4a9c-3c15-4519-b93b-ca9dd55f3c06" />

 WORKDIR /app
 COPY requirements.txt .
 RUN pip install -r requirements.txt
 These layers comes from cached
   <img width="924" height="461" alt="image" src="https://github.com/user-attachments/assets/ee436cd4-193c-4f11-9028-294cb503acd2" />

docker history output
   <img width="1021" height="801" alt="image" src="https://github.com/user-attachments/assets/01a5200c-22ec-40c9-b1c4-34d51d8524c3" />

# Question 5: Docker volume
1. Create a named volume hello-data
   ```bash
   docker volume create hello-data
   ```
2. To inspect the volume
   ```bash
   docker volume inspect hello-data
   ```
3. To run the app with volume mounted at /data and call it five times
   ```bash
   docker run -d --name hello-volume -p 5000:5000 -v hello-data:/data hello-app:v1
   curl http://localhost:5000
   curl http://localhost:5000
   curl http://localhost:5000
   curl http://localhost:5000
   curl http://localhost:5000
   ```
4. To remove the container and start a new one with same volume and to show the count continues
   ```bash
   docker rm -f hello-volume
   docker run -d --name hello-volume2 -p 5000:5000 -v hello-data:/data hello-app:v1
   curl http://localhost:5000
   ```
5. To run python:3.12-slim with a bind mount of your project folder and show that a file edited on the host is visible inside
   ```bash
   echo "File created on host" > bindmount.txt
   docker run --rm -v "$PWD":/bindm python:3.12-slim cat /bindm/bindmount.txt
   echo "File modified on host" > bindmount.txt
   docker run --rm -v "$PWD":/bindm python:3.12-slim cat /bindm/bindmount.txt
   ```
6. Compare named volumes and bind mounts:
 
 Named Volumes- It is the storage which is entirely managed by docker. The data persists even after a container is removed.
 
 Bind Mounts- Bind mounts connects to a folder on the host machine to a folder inside a container. And it is managed by the user

 docker volume creation and inspect output
 <img width="694" height="244" alt="image" src="https://github.com/user-attachments/assets/ec17fdad-410e-4d4b-9d90-70c6789217a8" />

 <img width="926" height="340" alt="image" src="https://github.com/user-attachments/assets/4af5737f-fb19-49e0-ae9f-a2177a509d3c" />
 Here the count continues even after removing the container and start a new one with the same volume

 <img width="786" height="21" alt="image" src="https://github.com/user-attachments/assets/76ed20ef-251d-47e1-9147-a8890cdeaedd" />
 <img width="1064" height="86" alt="image" src="https://github.com/user-attachments/assets/2bfed8c7-13de-4ccd-b5c5-00d15bde31b1" />

## Question 6: Docker network
1. To create a bridge network hello-net
   ```bash
   docker network create hello-net
   ```
2. Run web1 app on the hello-net network
   ```bash
   docker run -d --name web1 --network hello-net hello-app:v1
   ```
3. Run web2 app on the hello-net network and call  http://web1:5000 from inside it, using Python’s urllib
   ```bash
   docker run -d --name web2 --network hello-net hello-app:v1
   docker exec -it web2 sh
   $ python
   Python 3.12.16 (main, Dec 19 2026, 03:02:40) [GCC 14.2.0] on linux
   Type "help", "copyright", "credits" or "license" for more information.
   >>> import urllib.request
   >>> response = urllib.request.urlopen("http://web1:5000")
   >>> print(response.read().decode())
   Hello from Python! Visits: 1
   
   >>> exit()
   $ exit
   ```
4. To stop and remove web1 and web2
   ```bash
   docker rm -f web1 web2
   ```
5. To start both containers on default bridge
   ```bash
    docker run -d --name web1 hello-app:v1
     docker run -d --name web2 hello-app:v1
   ```
6. Calling web1 from inside web2
   ```bash
    docker exec -it web2 sh
   $ python
   Python 3.12.16 (main, Dec 19 2026, 03:02:40) [GCC 14.2.0] on linux
   Type "help", "copyright", "credits" or "license" for more information.
   >>> import urllib.request
   >>> response=urllib.request.urlopen("http://web1:5000")
   ```
   socket.gaierror: [Errno -2] Name or service not known
   
   It happens because the default bridge does not provide automatic conatiner-name DNS resolution whereas a custom bridge network provides automatic conatiner-name DNS resolution.

7. To inspect hello-net network
   ```bash
    docker network inspect hello-net
   ```
<img width="922" height="983" alt="image" src="https://github.com/user-attachments/assets/304c3df8-77b3-4436-98ee-62e091baee21" />
<img width="713" height="363" alt="image" src="https://github.com/user-attachments/assets/e160436c-3aed-4899-935c-c5be429acee4" />
<img width="593" height="725" alt="image" src="https://github.com/user-attachments/assets/62d85336-7151-48ae-b2dc-2343659df4a3" />

IP addresses:

web1: 172.19.0.2
web2: 172.19.0.3




   



   



  










