# docker compose 활용
## ELK ( Elasticsearch + Logstash + Kibana )
### 1 Container (elk)
```
//memory 최소 2기가 이상 필요
$ sudo sysctl -w vm.max_map_count=262144
$ sudo service docker restart

//Java 8 Install 
$ sudo apt-get update
$ sudo apt-get install openjdk-8-jdk
$ java -version

// docker-compose를 활용한 ELK container load (using yaml file)
$ mkdir elk
$ cd elk
$ vi docker-compose.yml

version: '3.3'
services:
    elk:
        image: sebp/elk:671
        ports:
            - "5601:5601" # Kibana
            - "9200:9200" # Elasticsearch
            - "5044:5044" # Logstash
        restart: always
        environment:
            - ES_JAVA_OPTS=-Xmx1g -Xms1g
```
### Clustering
```
version: '2.2'
services:
  elasticsearch:
    container_name: elk_m
    image: elasticsearch:6.5.3
    environment:
      - cluster.name=LDCC-cluster
      - node.name=master-node1
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms1g -Xmx1g"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - es1:/usr/share/elasticsearch/data
    ports:
      - 9200:9200
      - 9300:9300
    networks:
      - esnet
    stdin_open: true
    tty: true
  elasticsearch1:
    container_name: elk_d1
    image: elasticsearch:6.5.3
    environment:
      - cluster.name=LDCC-cluster
      - node.name=data-node1
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
      - "discovery.zen.ping.unicast.hosts=elasticsearch"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - es2:/usr/share/elasticsearch/data
    ports:
      - 9301:9300
    networks:
      - esnet
    stdin_open: true
    tty: true
    depends_on:
      - elasticsearch
  elasticsearch2:
    container_name: elk_d2
    image: elasticsearch:6.5.3
    environment:
      - cluster.name=LDCC-cluster
      - node.name=data-node2
      - bootstrap.memory_lock=true
      - "ES_JAVA_OPTS=-Xms512m -Xmx512m"
      - "discovery.zen.ping.unicast.hosts=elasticsearch1"
    ulimits:
      memlock:
        soft: -1
        hard: -1
    volumes:
      - es3:/usr/share/elasticsearch/data
    ports:
      - 9302:9300
    networks:
      - esnet
    stdin_open: true
    tty: true
    depends_on:
      - elasticsearch
  kibana:
    container_name: kibana
    image: kibana:6.5.3
    ports:
      - 5601:5601
    networks:
      - esnet
    depends_on:
      - elasticsearch
      - elasticsearch1
      - elasticsearch2
volumes:
  es1:
    driver: local
  es2:
    driver: local
  es3:
    driver: local
networks:
  esnet:
```