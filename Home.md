Welcome to **asg-docker**!

# Getting Started
Summary of helpful tutorials and beginner-level information about docker provided by [lukasheinrich](https://github.com/lukasheinrich).

## Docker Commands

* `docker run <image> <command>` starts a new container based on the image -- each time you get a fresh machine
* to reattach a previous container that you started, run `docker start <container id>`
* to get the container id, look at the output of `docker ps -a`
* to delete a container, use `docker rm <container id>`
* to search for public images from DockerHub, use the `search` command. For example, ` docker search lukasheinrich/` will list all the images in lukasheinrich's registry. More on the [search](https://docs.docker.com/engine/reference/commandline/search/) command.

## QuickAna Tutorial
### on lxplus
1. Sign up for a [Carina](https://getcarina.com/) account. Carina gives you access to a docker-enabled cluster.

2. Follow these instructions:
<a href="https://asciinema.org/a/7y3af762uax4o82uvk5z8b93u" target="_blank"><img src="https://asciinema.org/a/7y3af762uax4o82uvk5z8b93u.png" width="849"/></a><BR>
`carina create <clustername>` creates a cluster, in this case called `asgdemo`<BR>
`eval $(carina env <clustername>)` correctly sets up the environment so that the `docker` command can talk to the cluster <BR>
with `docker run -it ubuntu bash`, one of the machines in the carina cluster will download the docker image, start up a container and drop you right inside of it

3. `git clone https://github.com/lukasheinrich/quickana-tutorial`

4. Follow these instructions:<BR>
<a href="https://asciinema.org/a/8nznzbjno6whyv2ch1bqpf3a6" target="_blank"><img src="https://asciinema.org/a/8nznzbjno6whyv2ch1bqpf3a6.png" width="726"/></a>

### on a Mac

1. `git clone https://github.com/lukasheinrich/quickana-tutorial` (download the repository)

2. `cd quickana-tutorial`

3. Launch the Docker Quickstart Terminal. For info about how to install it, click [here](https://docs.docker.com/mac/step_one/).

4. `docker build -t asgdemotag .` (build the image)

5. `docker run -it -v $PWD:/workdir asgdemotag bash` <BR>
Note: `-v <path outside container>:<path inside container>` is used to bind a directory on your Mac to the container, to easily transfer and access the output directly on your computer.

6. `./tests/travistest.sh` (run the analysis) 