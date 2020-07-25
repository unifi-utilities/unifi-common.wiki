Here's how to properly upgrade a container the Docker way. (Also the podman way.)

1) Update container

`podman pull docker.io/path/to/application`

2) Stop old container and remove it

`podman stop _containername_`

`podman rm _containername_`

3) Start it back up

`podman run -d ...` _(Your full run line for that specific application.)_

4) Done!