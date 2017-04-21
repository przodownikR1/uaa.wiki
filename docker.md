> `sudo apt-get install linux-image-extra-$(uname -r) linux-image-extra-virtual`

> `sudo apt-get install  apt-transport-https  ca-certificates  curl software-properties-common`


> `curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -`

> `sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu  $(lsb_release -cs)  stable"`


> `sudo apt-get update`


> `sudo apt-get install docker-ce `

> `docker run -d -p 5000:5000 --restart always --name registry registry:2`

> `scalatech/zipkin-dashboard          0.1                 b9fc22750e5e        13 seconds ago      687 MB`
> `scalatech/user-service              0.1                 80a5b1951626        14 seconds ago      709 MB`
> `scalatech/discovery-service         0.1                 2f08d3884163        16 seconds ago      694 MB`
> `scalatech/nbp-service               0.1                 10c001927b14        16 seconds ago      723 MB`
> `scalatech/config-server             0.1                 2cd98a381805        16 seconds ago      727 MB`
> `scalatech/car-service               0.1                 892bc520ad5d        16 seconds ago      709 MB`
> `scalatech/microservices-dashboard   0.1                 bdb00c47d672        16 seconds ago      696 MB`
> `scalatech/gateway-api               0.1                 592ada297bc6        16 seconds ago      710 MB`
> `scalatech/admin-dashboard           0.1                 957f6200de93        17 seconds ago      691 MB`
> `scalatech/hystrix-dashboard         0.1                 67f41586782a        19 seconds ago      688 MB`
> `logstash                            1.0                 58bc4f0474e4        54 minutes ago      599 MB`


> `docker tag b9fc22750e5e localhost:5000/zipkin-dashboard`
> `docker tag 80a5b1951626 localhost:5000/user-service`
> `docker tag 2f08d3884163 localhost:5000/discovery-service`
> `docker tag 10c001927b14 localhost:5000/nbp-service`
> `docker tag 2cd98a381805 localhost:5000/config-server`
> `docker tag 892bc520ad5d localhost:5000/car-service`
> `docker tag bdb00c47d672 localhost:5000/microservices-dashboard`
> `docker tag 592ada297bc6 localhost:5000/gateway-api`
> `docker tag 957f6200de93 localhost:5000/admin-dashboard`
> `docker tag 67f41586782a localhost:5000/hystrix-dashboard`
> `docker tag 58bc4f0474e4 localhost:5000/logstash:1.0`



> `docker push localhost:5000/zipkin-dashboard`
> `docker push localhost:5000/user-service`
> `docker push localhost:5000/car-service`
> `docker push localhost:5000/gateway-api`
> `docker push localhost:5000/nbp-service`
> `docker push localhost:5000/discovery-service`
> `docker push localhost:5000/config-server`
> `docker push localhost:5000/microservices-dashboard`
> `docker push localhost:5000/hystrix-dashboard`
> `docker push localhost:5000/admin-dashboard`
> `docker push localhost:5000/logstash:1.0`






> `docker build -t logstash:1.0 .`





