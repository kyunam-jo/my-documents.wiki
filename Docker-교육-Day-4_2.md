## Docker Private Registry
### Docker registry 설치
1. registry image download ( + docker registry web )
    ```
    $ docker pull registry
    $ docker pull hyper/docker-registry-web
    ```
2. insecure-registry 설정 추가
    ```
    $ docker system info
    ...
     Insecure Registries:
      127.0.0.0/8
    ...

    $ sudo vi /etc/docker/daemon.json
    { "insecure-registries":["192.168.56.107:5000"] }

    $ docker system info
    ...
     Insecure Registries:
      192.168.56.107:5000
      127.0.0.0/8
    ...
    ```
3. registry container run
    ```
    $ docker run -d --name local_registry \
    -e SETTINGS_FLAVER=dev -e STORAGE_PATH=/home/jeff/priv_regi \
    -v /opt/data/registry:/home/jeff/priv_regi \
    -p 5000:5000 \
    registry
    ```
4. registry web ui (https://hub.docker.com/r/hyper/docker-registry-web)
    ```
    $ docker run -it -p 9999:8080 --name registry-web \
    --link local_registry \
    -e REGISTRY_URL=http://192.168.56.107:5000/v2 \
    -e REGISTRY_NAME=192.168.56.107:5000 \
    hyper/docker-registry-web
    ```