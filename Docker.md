## Create pharo docker image
Example Dockerfile excerpt below [from Norbert Hartl](http://forum.world.st/Linux-installation-tp5067796p5067814.html) creates an image called `pharo6-32` with the OBS linux vm installed and the pharo7 vm downloaded so you can try which one is better:
```Dockerfile
# 
# Pharo6 Dockerfile 
# 

FROM ubuntu:16.04 

# Add opensuse repository and install pharo6 binary from there 
RUN \ 
  apt-get update && \ 
  apt-get install -y wget curl unzip inetutils-ping && \ 
  wget -q http://download.opensuse.org/repositories/devel:/languages:/pharo:/stable/xUbuntu_16.04/Release.key -O- | apt-key add - && \ 
  echo 'deb http://download.opensuse.org/repositories/devel:/languages:/pharo:/stable/xUbuntu_16.04/ ./' > /etc/apt/sources.list.d/pharo6.list && \ 
  dpkg --add-architecture i386 && \ 
  apt-get update && \ 
  apt-get install -y pharo6-32 pharo6-sources-files && \ 
  rm -rf /var/lib/apt/lists/* 

RUN mkdir -p /pharo-vm/32 \ 
    && cd /pharo-vm/32 \ 
    && curl get.pharo.org/vm70 | bash 
```

## Create a Dockerfile for a Pharo application

The following example is [from Norbert Hartl](http://forum.world.st/Linux-installation-tp5067796p5067814.html)
```Dockerfile
## Usage: Put `Project.image` and `start.st` in the same directory. The script will be run in the Pharo image when the Docker image is started
FROM pharo6-32 

RUN apt-get update && apt-get install -y curl 

COPY Project.image start.st /opt/ 

# Define working directory. 
WORKDIR /opt 

# Define default command. 
#CMD "/usr/bin/pharo6-32" "--mmap" "64m" "/opt/Project.image" "--no-default-preferences" "st" "/opt/start.st" 
CMD "/pharo-vm/32/pharo" "--mmap" "64m" "/opt/Project.image" "--no-default-preferences" "st" "/opt/start.st" 

EXPOSE 3000 
```

# Further Research
1. [Dockerfile getting started](https://docs.docker.com/engine/reference/builder/#usage)
2. [Dockerfile Best Practices](https://docs.docker.com/develop/develop-images/dockerfile_best-practices/#volume)