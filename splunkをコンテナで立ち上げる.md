docker-compose.yml  
```
version: '3'
services:
  mysplunk:
    image: splunk/splunk:latest
    ports:
      - "8000:8000"
    environment:
      - SPLUNK_PASSWORD=password
      - SPLUNK_START_ARGS=--accept-license
    volumes:
      - splunk-var:/opt/splunk/var
      - splunk-etc:/opt/splunk/etc
volumes:
  splunk-var:
  splunk-etc:
```