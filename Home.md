## Build Docker container:

`docker built -t alc .`

## Run Docker container:

```docker run --name=alc --restart=always --detach=true --volume=`pwd`:/srv/shiny-server/ --publish=3800:3838 alc```