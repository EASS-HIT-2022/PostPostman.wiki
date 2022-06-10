# Welcome to the PostPostman setup wiki page!
## Please follow the following installation steps (do this after you did setup of server side!):
1. Angular app* > Download MONGODB image
* > clone from git repo
`git clone https://github.com/EASS-HIT-2022/PostPostmanClient.git`
* > Build the image
`docker build . -t postpostclient:{{version-number}}`
* > Run the PostPostmanClient container
`docker run -p 8000:8000 -p 80:80 postpostmanclient:{{version-number}}`