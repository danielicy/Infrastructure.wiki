net core over docker:

*     to build project:  sudo docker build -t analysta.collector .

*     to run app:  sudo docker run --name analysta-collector -d --restart unless-stopped analysta.collector

*     to start docker on boot: [Start docker on boot](https://linux.how2shout.com/how-to-start-docker-container-automatically-on-boot-in-linux/)
  [https://linux.how2shout.com/how-to-start-docker-container-automatically-on-boot-in-linux/](start docker on boot)

* to see console log:  docker logs analysta-collector

* to enter docker fs: docker exec -it b9 sh