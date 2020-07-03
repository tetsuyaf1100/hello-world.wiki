* docker-compose.yml  
```
version: "3.7"
services:
  elasticsearch:
    image: elasticsearch:7.8.0
    container_name: elasticsearch
    volumes:
      - .data/elasticsearch:/usr/share/elasticsearch/data:Z
    ports:
      - "9200:9200"
      - "9300:9300"
    environment:
      discovery.type: single-node

  kibana:
    image: kibana:7.8.0
    container_name: kibana
    environment:
      ELASTICSEARCH_URL: http://localhost:9200
    ports:
      - "5601:5601"
    depends_on:
      - elasticsearch
```


