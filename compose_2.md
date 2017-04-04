> version: '3'

> services:
>   redis:
>    container_name: redis   
>    image: redis
>    networks:
>      - backend
>    hostname: localhost
>    expose:
>    - "6379" 
>   config-server:
>     image: /config-server
>     container_name: config-server
>     hostname: localhost
>     networks:
>       - backend
>     depends_on:
>      - graphite   
>     links:
>     - graphite
>     expose:
>       - "8888"         
>     ports:
>       - "8888:8888"
>     environment:
>      - CONFIG_SERVER_URL=http://config-server:8888
>      - GRAPHITE-HOST=graphite
>      - ADMIN-SERVER=http://admin-dashboard:8040  
>      - EUREKA_SERVER=http://eureka-point:8761/eureka/ 
>      
>      
>   eureka-point:
>     image: /eureka-point
>     container_name: eureka-point
>     hostname: localhost
>     networks:
>      - backend 
>     depends_on:
>       - config-server
>       - graphite  
>      
>     links:
>      - config-server
>      - graphite    
>     expose:
>     - "8761"
>     ports:
>       - "8761:8761"           
>     environment:
>      - CONFIG_SERVER_URL=http://config-server:8888
>      - GRAPHITE-HOST=graphite
>      - ADMIN-SERVER=http://admin-dashboard:8040  
>      - EUREKA_SERVER=http://eureka-point:8761/eureka/
>      
>   admin-dashboard:    
>     image: /admin-dashboard    
>     container_name: admin-dashboard
>     hostname: localhost
>     networks:
>      - backend
>     depends_on:
>      - config-server
>      - eureka-point
>      - graphite
>    
>     links:
>      - config-server
>      - eureka-point  
>      - graphite         
>     expose:
>     - "8040"
>     ports:
>       - "8040:8040"
>     environment:
>      
>      - CONFIG_SERVER_URL=http://config-server:8888
>      - GRAPHITE-HOST=graphite
>      - ADMIN-SERVER=http://admin-dashboard:8040  
>      - EUREKA_SERVER=http://eureka-point:8761/eureka/
>   zipkin-dashboard:
>     image: /zipkin-dashboard
>     container_name: zipkin-dashboard
>     hostname: localhost
>     networks:
>      - backend
>     depends_on:
>      - config-server
>      - eureka-point
>      - graphite
>     
>     links:
>      - config-server
>      - eureka-point
>      - admin-dashboard  
>      - graphite          
>     expose:     
>      - "8060"     
>     ports:
>     - "8060:8060"
>     environment:
>      - CONFIG_SERVER_URL=http://config-server:8888
>      - GRAPHITE-HOST=graphite
>      - ADMIN-SERVER=http://admin-dashboard:8040  
>      - EUREKA_SERVER=http://eureka-point:8761/eureka/   
>  
>   graphite:
>     image:  hopsoft/graphite-statsd 
>     container_name: graphite
>     hostname: localhost
>     networks:
>      - backend          
>     expose: 
>      - "81"
>     ports:
>     - "2003:2003"
>     - "2004:2004"
>     - "2023:2023"
>     - "2024:2024"
>     - "8125:8125"
>     - "8126:8126"
>     
>   grafana:
>     image: grafana/grafana:latest
>     hostname: localhost
>     networks:
>      - backend
>     expose:
>      - "3000"
>     ports: 
>     - "3000:3000"  
>     
>   cadvisor:
>    image:  google/cadvisor:latest
>    container_name: cadvisor
>    hostname: localhost
>    detach: true
>    restart: always
>    networks:
>     - backend
>    expose:
>     - "8080"
>    volumes:
>     - /:/rootfs:ro
>     - /var/run:/var/run:rw
>     - /sys:/sys:ro
>     - /var/lib/docker:/var/lib/docker:ro    
>    ports:
>     - "8080:8080"
>     
>   dockerui:
>    image:  elegoev/dockerui
>    hostname: localhost
>    networks:
>     - backend
>    volumes:
>     - /var/run/docker.sock:/var/run/docker.sock
>    ports:
>    - "9000:9000"
>   
>     
> networks: 
>   backend:
>    driver: bridge
>    #external: true
>      