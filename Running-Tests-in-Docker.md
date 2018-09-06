For example,

```Dockerfile
FROM ubuntu:18.04
  
RUN apt-get update && \
    apt-get install -y vim openjdk-8-jdk maven python git curl libswt-gtk-3-java xvfb ratpoison && \
    cd && \
    curl https://dl.google.com/dl/cloudsdk/channels/rapid/downloads/google-cloud-sdk-214.0.0-linux-x86_64.tar.gz | \
        tar -zxf - && \
    google-cloud-sdk/bin/gcloud components install app-engine-java --quiet

ENV JAVA_HOME /usr/lib/jvm/java-8-openjdk-amd64
ENV DISPLAY :99

CMD cd && \
    git clone https://github.com/GoogleCloudPlatform/google-cloud-eclipse.git && \
    ( Xvfb :99 & ) && \
    sleep 3 && \
    ( ratpoison & ) && \
    ( cd google-cloud-eclipse && \
      mvn -V -B -N io.takari:maven:wrapper -Dmaven=3.5.0 && \
      ./mvnw -V -B --fail-at-end -Ptravis verify ) && \
    tar -zcf m2-cache-new.tar.gz .m2
```

```
# Build an image
$ docker build -t ct4e-build-ubuntu .
# Run in a container
$ docker run ct4e-build-ubuntu
```