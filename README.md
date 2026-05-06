# Simple-503
A lightweight good-looking docker image for circumstances like service down for maintenance or overloaded. Look like this.
![](./docs/demo.gif)

The index.html will automatically reload every minute. 
## Build
```
sudo docker build -t simple503 .
sudo docker run -d -p <hostport>:80 --name simple503 simple503
```

## Usage
```
sudo docker container [start | stop] simple503
```