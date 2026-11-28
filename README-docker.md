# To build and run this application using Docker:
1. `docker build -t hw-ruby-intro.` This will build a Docker image for this application based on Ruby 4.0.10, and assigns
the image name of `hw-ruby-intro`. Following this command, you should see the image in the Docker Desktop application. Note that
it is not yet a running container.

2. `docker run -it --name ruby-intro-app hw-ruby-intro`. This will run the specified image (`hw-ruby-intro`) with the following options:
   * --it provides an interactive terminal in the container once running.
   * --name cookie-demo-app: Assigns a predictable name to the running container so you don't have to look up a randomly generated container ID later.
