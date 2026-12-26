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
<img width="638" height="348" alt="image" src="https://github.com/user-attachments/assets/45098371-8288-425c-b308-6bbfe1fabdad" />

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
1. Docker version and system information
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










