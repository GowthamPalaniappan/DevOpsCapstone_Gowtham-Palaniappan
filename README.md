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

Backlogs with 6 stories
<img width="1088" height="359" alt="image" src="https://github.com/user-attachments/assets/cdff2c5b-ab6a-463e-9d54-126264986789" />
Active board at the start
<img width="1582" height="875" alt="image" src="https://github.com/user-attachments/assets/357dcdd5-9f9b-44c7-9d49-a83968745799" />
Active board at the end
<img width="1590" height="880" alt="image" src="https://github.com/user-attachments/assets/e4584e5e-125a-4092-bfe8-8f82d94548e7" />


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

## Question 7: Docker Compose

Commands Used:
   ```bash
   vim .env
   vim docker-compose.yml
   docker compose up -d --build
   docker compose ps
   docker compose logs
   curl http://localhost:5000
   curl http://localhost:5003
   docker compose down
   ```
   .env
   
   <img width="415" height="34" alt="Screenshot 2026-12-26 205358" src="https://github.com/user-attachments/assets/af71cfc3-a9b3-425e-a172-6d0e675bcc5c" />

docker-compose.yml

<img width="753" height="703" alt="Screenshot 2026-12-26 205320" src="https://github.com/user-attachments/assets/89dfb743-ac1b-4ce9-a72d-d17940931e1c" />

<img width="930" height="771" alt="Screenshot 2026-12-26 210343" src="https://github.com/user-attachments/assets/2f48767d-3971-4e42-b9aa-252a6c0ceea2" />
docker compose ps output and both services responses

<img width="1317" height="494" alt="Screenshot 2026-12-26 210407" src="https://github.com/user-attachments/assets/6b54f9ce-cd25-48dc-9073-bd8045f2eeb3" />

## Question 8: Kubernetes on minikube
Commands Used:
   ```bash
   minikube start --driver=docker
   kubectl cluster-info
   kubectl get nodes
   kubectl get pods -n kube-system
   kubectl create namespace capstone
   minikube image load hello-app:v2
   ```
 Q. Describe the roles of the API server, scheduler, etcd and kubelet in one line each

 API Sever: It is the main entry point for kubernetes and handles the request from users.
 
 Scheduler: It decides which node should run a newly created pod
 
 etcd: Maintains kubernetes cluster data and configurations
 
 Kubelet: It ensures the containers inside the pods are running properly. And it runs on each worker node.

 
   <img width="936" height="547" alt="Screenshot 2026-12-26 211655" src="https://github.com/user-attachments/assets/1608d00d-3365-4e92-b612-8ac4894e55d6" />

## Question 9: Kubernetes containers

Commands Used:
   ```bash
   vim deployment.yaml
   vim service.yaml
   kubectl apply -f deployment.yaml
   kubectl apply -f service.yaml
   kubectl get deployments -n capstone
   kubectl get pods -n capstone
   kubectl get services -n capstone
   minikube service hello-service -n capstone
   ```
   Scale to four replicas:
   ```bash
   kubectl scale deployment hello-app --replicas=4 -n capstone
   kubectl get pods -n capstone
   ```
   Delete a pod and verify replacement:
   ```bash
   kubectl delete pod hello-app-6c46ff9cdd-mpzm2 -n capstone
   kubectl get pods -n capstone
   ```
   Rolling Update:
   ```bash
   docker build -t hello-app:v3 .
   minikube image load hello-app:v3
   kubectl set image deployment/hello-app hello-app=hello-app:v3 -n capstone
   kubectl rollout status deployment/hello-app -n capstone
   ```
   Rollout history:
   ```bash
   kubectl rollout history deployment/hello-app -n capstone
   ```
   Rollback:
   ```bash
   kubectl rollout undo deployment/hello-app -n capstone
   kubectl rollout status deployment/hello-app -n capstone
   kubectl rollout history deployment/hello-app -n capstone
   ```
deployment.yaml

<img width="362" height="689" alt="Screenshot 2026-12-26 223347" src="https://github.com/user-attachments/assets/9e364906-d162-40f0-ba66-5839c701c91a" />

service.yaml

<img width="217" height="234" alt="Screenshot 2026-12-26 223441" src="https://github.com/user-attachments/assets/3ecd9c88-0da7-49ef-b001-46e718505d0a" />

<img width="837" height="546" alt="Screenshot 2026-12-26 230140" src="https://github.com/user-attachments/assets/b24b041a-00bd-464e-8041-9a41768123be" />
<img width="925" height="430" alt="Screenshot 2026-12-26 230227" src="https://github.com/user-attachments/assets/f94b6650-dba0-4be8-a961-f6b643bfdcbd" />
<img width="1056" height="810" alt="Screenshot 2026-12-26 230322" src="https://github.com/user-attachments/assets/cd68dbe0-c494-4b2d-96c0-fc66bb6e8adb" />
<img width="1894" height="341" alt="Screenshot 2026-12-26 230404" src="https://github.com/user-attachments/assets/edecd831-120a-45dd-b340-870863de47ea" />
App response:


<img width="278" height="121" alt="Screenshot 2026-12-26 221236" src="https://github.com/user-attachments/assets/ae6d05af-84ba-4e6a-b38e-5ecfdb5235f5" />

## Question 10: Kubernetes volume
Commands Used:
```bash
vim pvc.yaml
kubectl apply -f pvc.yaml
kubectl scale deployment hello-app --replicas=1 -n capstone
kubectl get pods -n capstone
vim deployment.yaml
kubectl apply -f deployment.yaml
kubectl rollout status deployment/hello-app -n capstone
minikube service hello-service -n capstone
kubectl get pods -n capstone
kubectl delete pod hello-app-6fbbd578f9-npzpv -n capstone
kubectl get pods -n capstone
minikube service hello-service -n capstone
vim config.txt
kubectl create configmap hello-config --from-file=config.txt -n capstone
kubectl get configmap hello-config -n capstone
vim deployment.yaml
kubectl apply -f deployment.yaml
kubectl rollout status deployment/hello-app -n capstone
kubectl get pods -n capstone
kubectl exec -it POD_NAME -n capstone -- cat /config/config.txt
```
Q. Explain the difference between emptyDir and a PersistentVolumeClaim
Ans: emptyDir: It is a blank folder for a pod when it starts on a node.Containers inside the pod can share files there.It gets deleted after the pod is deleted.
PersistentVolumeClaim: It is a durable storage where the data persists even after pod deletion.

pvc.yaml

<img width="257" height="199" alt="Screenshot 2026-12-27 013953" src="https://github.com/user-attachments/assets/4a3f2110-d436-441f-a223-d5157cb52e91" />

config.txt

<img width="303" height="42" alt="Screenshot 2026-12-27 015514" src="https://github.com/user-attachments/assets/9c4120cd-b7ba-4994-9328-4977b51b739b" />

deployment.yaml

<img width="367" height="950" alt="Screenshot 2026-12-27 015922" src="https://github.com/user-attachments/assets/dc66f10d-3ea6-49e0-8e9e-c98fe7c407bf" />

<img width="927" height="92" alt="Screenshot 2026-12-27 015556" src="https://github.com/user-attachments/assets/ad1e5667-705c-4c52-82fa-8fa177d7257a" />
<img width="912" height="921" alt="Screenshot 2026-12-27 015635" src="https://github.com/user-attachments/assets/e0355c6f-0eb6-4895-8462-2e85089de8bb" />
<img width="1043" height="341" alt="Screenshot 2026-12-27 015657" src="https://github.com/user-attachments/assets/8865d9bf-aae4-4387-9542-55b7ac52d161" />
get pv,pvc output
<img width="1532" height="107" alt="Screenshot 2026-12-27 020030" src="https://github.com/user-attachments/assets/0cae1812-940a-4d9f-8af8-3f46cd3713b2" />

## Question 11: Ansible playbook
Commands Used:
```bash
vim hosts.ini
vim ansible.cfg
vim deploy.yml
ansible-galaxy collection install community.docker
ansible-playbook deploy.yml -bK
curl http://localhost:5002
ansible-playbook deploy.yml -bK
```
hosts.ini

<img width="323" height="48" alt="image" src="https://github.com/user-attachments/assets/8a3073f1-1cd3-461c-84fd-f21c14c3adcb" />

ansible.cfg

<img width="229" height="51" alt="image" src="https://github.com/user-attachments/assets/58262709-793f-49a3-ab0f-9ac923d02e36" />

deploy.yml

<img width="470" height="848" alt="image" src="https://github.com/user-attachments/assets/9d484946-3bc1-4872-8acd-230fe756a7ab" />

<img width="930" height="124" alt="image" src="https://github.com/user-attachments/assets/a6166321-0488-44e7-b69a-e794aee5d4fb" />
<img width="942" height="896" alt="image" src="https://github.com/user-attachments/assets/4ec7b887-9904-4e9e-b923-00198661f7e6" />


## Question 12: Jenkins simple pipeline

Commands Used:
 ```bash
 docker start jenkins
 docker exec -u root -it jenkins bash
 #apt update
 #apt install -y python3 python3-venv python3-pip
 #exit
 vim test_app.py
 vim Jenkinsfile
 ```
 Git commit:
 ```bash
 git add .
 git status
 git commit -m "Add capstone project files"
 git push -u origin main
 ```
 Modifying the greetings in app.py and run it again and verify
 ```bash
 curl http://localhost:5001
 vim app.py
 git add app.py
 git commit -m "Update app.py"
 git push origin main
  curl http://localhost:5001
 ```
 In jenkins create a new item named DevOps-Capstone and select pipeline. In configuration, select Defenition as from SCM and choose SCm as Git and add the repository url and branch specifier */main and script path is Jenkinsfile. Click save and start the build. And the modify app.py, push it to github and start the build again and check using curl.

 test_app.py

 <img width="454" height="167" alt="image" src="https://github.com/user-attachments/assets/b225716a-9949-4c50-87c7-eb5512233c6d" />

 Jenkinsfile

 <img width="583" height="819" alt="image" src="https://github.com/user-attachments/assets/09b4a017-9ada-44d7-8eb7-2952db997c08" />

<img width="450" height="35" alt="image" src="https://github.com/user-attachments/assets/88aaa287-98c1-4b46-b986-0079e7981ba7" />
<img width="640" height="238" alt="image" src="https://github.com/user-attachments/assets/3d6a3331-7047-4c51-ac85-9e1f410fe6c9" />
<img width="430" height="372" alt="image" src="https://github.com/user-attachments/assets/8a7c8ce2-307a-4da0-b539-5147e8265879" />
<img width="602" height="269" alt="image" src="https://github.com/user-attachments/assets/6bed068b-8549-47b0-99ff-ee441813b581" />
<img width="569" height="183" alt="image" src="https://github.com/user-attachments/assets/c02ea6c2-9bf2-4a6c-8f9f-d548b7d79be0" />
<img width="558" height="296" alt="image" src="https://github.com/user-attachments/assets/60b472f6-5d18-4105-bda2-93cbf392d5cd" />

console output
```bash
Started by user Gowtham Palaniappan
Obtained Jenkinsfile from git https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan.git
[Pipeline] Start of Pipeline
[Pipeline] node
Running on Jenkins in /var/jenkins_home/workspace/DevOps-Capstone
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Declarative: Checkout SCM)
[Pipeline] checkout
Selected Git installation does not exist. Using Default
The recommended git tool is: NONE
No credentials specified
 > git rev-parse --resolve-git-dir /var/jenkins_home/workspace/DevOps-Capstone/.git # timeout=10
Fetching changes from the remote Git repository
 > git config remote.origin.url https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan.git # timeout=10
Fetching upstream changes from https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan.git
 > git --version # timeout=10
 > git --version # 'git version 2.47.3'
 > git fetch --tags --force --progress -- https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git rev-parse refs/remotes/origin/main^{commit} # timeout=10
Checking out Revision 3410ce8f3a841c7fefa54db2ecb6c1764b8a600a (refs/remotes/origin/main)
 > git config core.sparsecheckout # timeout=10
 > git checkout -f 3410ce8f3a841c7fefa54db2ecb6c1764b8a600a # timeout=10
Commit message: "Merge branch 'main' of https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan"
First time build. Skipping changelog.
[Pipeline] }
[Pipeline] // stage
[Pipeline] withEnv
[Pipeline] {
[Pipeline] stage
[Pipeline] { (Checkout)
[Pipeline] checkout
Selected Git installation does not exist. Using Default
The recommended git tool is: NONE
No credentials specified
 > git rev-parse --resolve-git-dir /var/jenkins_home/workspace/DevOps-Capstone/.git # timeout=10
Fetching changes from the remote Git repository
 > git config remote.origin.url https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan.git # timeout=10
Fetching upstream changes from https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan.git
 > git --version # timeout=10
 > git --version # 'git version 2.47.3'
 > git fetch --tags --force --progress -- https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan.git +refs/heads/*:refs/remotes/origin/* # timeout=10
 > git rev-parse refs/remotes/origin/main^{commit} # timeout=10
Checking out Revision 3410ce8f3a841c7fefa54db2ecb6c1764b8a600a (refs/remotes/origin/main)
 > git config core.sparsecheckout # timeout=10
 > git checkout -f 3410ce8f3a841c7fefa54db2ecb6c1764b8a600a # timeout=10
Commit message: "Merge branch 'main' of https://github.com/GowthamPalaniappan/DevOpsCapstone_Gowtham-Palaniappan"
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Setup)
[Pipeline] sh
+ python3 -m venv .venv
+ .venv/bin/pip install -r requirements.txt
Requirement already satisfied: flask in ./.venv/lib/python3.13/site-packages (from -r requirements.txt (line 1)) (3.1.3)
Requirement already satisfied: blinker>=1.9.0 in ./.venv/lib/python3.13/site-packages (from flask->-r requirements.txt (line 1)) (1.9.0)
Requirement already satisfied: click>=8.1.3 in ./.venv/lib/python3.13/site-packages (from flask->-r requirements.txt (line 1)) (8.5.1)
Requirement already satisfied: itsdangerous>=2.2.0 in ./.venv/lib/python3.13/site-packages (from flask->-r requirements.txt (line 1)) (2.2.0)
Requirement already satisfied: jinja2>=3.1.2 in ./.venv/lib/python3.13/site-packages (from flask->-r requirements.txt (line 1)) (3.1.6)
Requirement already satisfied: markupsafe>=2.1.1 in ./.venv/lib/python3.13/site-packages (from flask->-r requirements.txt (line 1)) (3.0.4)
Requirement already satisfied: werkzeug>=3.1.0 in ./.venv/lib/python3.13/site-packages (from flask->-r requirements.txt (line 1)) (3.1.9)
+ .venv/bin/pip install pytest
Requirement already satisfied: pytest in ./.venv/lib/python3.13/site-packages (9.2.0)
Requirement already satisfied: iniconfig>=2 in ./.venv/lib/python3.13/site-packages (from pytest) (2.3.1)
Requirement already satisfied: packaging>=24 in ./.venv/lib/python3.13/site-packages (from pytest) (26.4)
Requirement already satisfied: pluggy<2,>=1.6 in ./.venv/lib/python3.13/site-packages (from pytest) (1.7.0)
Requirement already satisfied: pygments>=2.15 in ./.venv/lib/python3.13/site-packages (from pytest) (2.21.1)
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Test)
[Pipeline] sh
+ .venv/bin/pytest test_app.py -v
============================= test session starts ==============================
platform linux -- Python 3.13.5, pytest-9.2.0, pluggy-1.7.0 -- /var/jenkins_home/workspace/DevOps-Capstone/.venv/bin/python3
cachedir: .pytest_cache
rootdir: /var/jenkins_home/workspace/DevOps-Capstone
collecting ... collected 1 item

test_app.py::test_home_route PASSED                                      [100%]

============================== 1 passed in 0.11s ===============================
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Deploy)
[Pipeline] sh
+ mkdir -p /var/jenkins_home/workspace/DevOps-Capstone/data
+ [ -f flask.pid ]
+ cat flask.pid
+ kill 1828
+ true
+ sleep 2
+ + echonohup 1747 env
 DATA_DIR=/var/jenkins_home/workspace/DevOps-Capstone/data JENKINS_NODE_COOKIE=dontKillMe .venv/bin/flask --app app run --host 0.0.0.0 --port 5001
[Pipeline] }
[Pipeline] // stage
[Pipeline] stage
[Pipeline] { (Verify)
[Pipeline] sh
+ seq 1 10
+ curl -f http://localhost:5001
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100    37  100    37    0     0  13314      0 --:--:-- --:--:-- --:--:-- 18500
I have modified this file! Visits: 3
+ break
+ curl -f http://localhost:5001
  % Total    % Received % Xferd  Average Speed   Time    Time     Time  Current
                                 Dload  Upload   Total   Spent    Left  Speed

  0     0    0     0    0     0      0      0 --:--:-- --:--:-- --:--:--     0
100    37  100    37    0     0  18753      0 --:--:-- --:--:-- --:--:-- 37000
I have modified this file! Visits: 4
+ echo 4
[Pipeline] archiveArtifacts
Archiving artifacts
[Pipeline] }
[Pipeline] // stage
[Pipeline] }
[Pipeline] // withEnv
[Pipeline] }
[Pipeline] // node
[Pipeline] End of Pipeline
Finished: SUCCESS
```




 








   

 


   



   



  










