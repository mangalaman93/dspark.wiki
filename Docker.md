## What is docker?
Docker is a tool that simplifies the process of creating a container. In order to create
a container, we need to create linux namespaces, cgroups, define capabilities and run
one or more than one processes inside this environment. Docker uses sensible defaults
to ensure security and isolation while providing customization points (by providing
command switches, for example) and creates a container by running a simple docker command.

Docker also allows us to create filesystem images, called docker images. This enables
packaging an application with its dependencies and ship it anywhere across the internet.
This not only ensures homogeneous environment for the application whenever it is executed,
but eases the installation process for the application as well.

## Why docker?
* Quick setup of development environment
* Simplifying deployment and upgrade process
* Easy orchestration using tools such as docker swarm, kubernetes, mesos
* Elastic deployment achieving horizontal scalability

## Why not run ssh daemon inside a docker container?
The SSH access provided by traditional Linux servers includes various security
mechanisms: permissions separation, identity management, authentication logs, and trusted
host keys. In ephemeral Docker containers, these features may not exist or work as
expected. Therefore, enabling SSH access to a container exposes it to a powerful method
of attack. Appropriate risks should be carefully weighed against the expected benefits.

## Why not run multiple processes inside a docker container?
Docker advocates running single process in a container. Running multiple processes in a
container can result in following issues -
* If a parent process dies without killing/waiting for all the child process, the child
  processes are not cleaned up on exit
* It is hard to ensure that all the processes are running in the container, or stop the
  container if a process(es) dies
* Difficult to collect logs for processes in the container
* Difficult to cleanly exiting processes on receiving the SIGTERM signal

## References
* PID 1 zombie reaping problem
  https://blog.phusion.nl/2015/01/20/docker-and-the-pid-1-zombie-reaping-problem/
