# Welcome to the PostPostman setup wiki page!
## Please follow the following installation steps:
1. MONGODB - if there isn't running mongodb server
* > Download MONGODB image
`docker pull mongo`
* > Run the mongodb container
`sudo docker run -it -v mongodata:/data/db -p 27017:27017 --name mongodb -d mongo`
2. Install PostPostmanExecutor
* > clone from git repo
`git clone https://github.com/EASS-HIT-2022/PostPostmanExecutor.git`
* > Build the image
`docker build . -t postpostmanexecutor:{{version-number}}`
* > Run the PostPostmanExecutor container
`docker run -p 3000:3000 postpostmanexecutor:{{version-number}}`
3. Install PostPostmanAPI
* > clone from git repo
`git clone https://github.com/EASS-HIT-2022/PostPostmanAPI.git`
* > Build the image
`docker build . -t postpostmanapi:{{version-number}}`
* > Run the PostPostmanAPI container
`docker run -p 80:80 -e MONGODB-CONNECTION-STRING='mongodb://localhost:27017' \ -e EXECUTOR-URL='http://localhost:3000/executeMonitor' postpostmanapi{{version-number}}`
note: if you are using mongodb server - change the mongodb connection string
2. Install PostPostmanShceduler
* > clone from git repo
`git clone https://github.com/EASS-HIT-2022/PostPostmanScheduler.git`
* > Build the image
`docker build . -t postpostmanscheduler:{{version-number}}`
* > Run the PostPostmanShceduler container
`docker run -e API-URL='http://localhost:80/' postpostmanscheduler:{{version-number}}`
