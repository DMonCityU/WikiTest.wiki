docker ps is a command used to list all the running containers on a [Docker](https://github.com/DMonCityU/WikiTest/wiki/Docker) [host](https://github.com/DMonCityU/WikiTest/wiki/host). When you execute this command, Docker will display a table with information about the currently running containers, including their container ID, name, image used to create the container, status, ports exposed by the container, and the command being executed by the container.

By default, docker ps will only show the running containers. However, you can use the -a option to show all containers, including the stopped ones. Here's an example command to list all containers, including the stopped ones:


docker ps -a

This command can be useful for managing and monitoring Docker containers running on a system. You can use it to check the status of your containers, get information about their network settings, and see which ports are being exposed by each container.