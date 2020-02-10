In the previous steps we've used a standard TensorFlow Docker image to run our code :whale: It worked great for our MNIST sample but as you build your experiments, you might start gathering requirements for additional libraries, downloads or other dependecies.

In your YAML you can run multiple commands and install libraries that you're missing like below:

```yaml
- step:
    name: Train MNIST model
    image: tensorflow/tensorflow:2.0.1-gpu-py3
    command: 
      - pip install mypackage
      - python train.py {parameters}
```

However, often it makes more sense to include those dependencies already in your Docker container, so you don't have to download them and run the same commands on every single execution.

There is a ton of documentation online about Docker images but we'll be brief here.
* :whale: In a _Dockerfile_ you describe what you need in your application. Here you write all the commands (like installation and updates) that should be ran to define your image.
* :hammer: You don't have to start from scratch - you can base your image on an existing Docker image and then just add on top of that the features you need. Keep in mind that generally speaking you'll want to keep only the required libraries in your image - a smaller image tends to mean that you get faster build and deploy times.
* :memo: We'll use a couple of commands to define our image, download libraries and updates and then run `pip install -r requirements.txt` to get our required libraries in.
* We'll then build the image, tag it and push it to a Docker Image repository. You can either store the Docker container as a public image, or store it as a private image that only you can access.

> :bulb::shark: Valohai currently supports private image repositories from Docker Hub and Azure Container Registry. You'll just need to define your repository and credentials in your organisation settings to allow Valohai to download private Docker Images.

You can find more information about building your own [Docker Images on our docs](https://docs.valohai.com/docker-images/) or across the interwebs.

### Build your Dockerfile

> :exclamation: Before we begin, make sure you [install Docker](https://docs.docker.com/install/) on your machine. 

Start by creating a `requirements.txt` where we'll list all the python libraries required to run our code. Right now this will be very simple as in it you can just add `tensorflow-gpu==2.0.1-gpu-py3`. That's our only requirement right now. In the next part of this tutorial we'll be looking at more requirements, when publish an endpoint for our digit prediction.

After that highly complex requirements list we'll create the actual Dockerfile called...`Dockerfile`. You can save this in the same folder as the rest of the files we've created in this tutorial.

```Dockerfile
# We'll use the nvidia/cuda image as our base
FROM nvidia/cuda:10.2-cudnn7-runtime-ubuntu18.04

# Set some common environmenta variables that Python uses
ENV LANG=C.UTF-8 LC_ALL=C.UTF-8

# Install lower level dependencies
# Run newest updates, install python etc.
RUN apt-get update --fix-missing && \
    apt-get install -y curl python3 python3-pip && \
    update-alternatives --install /usr/bin/python python /usr/bin/python3 10 && \
    update-alternatives --install /usr/bin/pip pip /usr/bin/pip3 10 && \
    apt-get clean && \
    apt-get autoremove && \
    rm -rf /var/lib/apt/lists/*

# Define our working directory
WORKDIR  /usr/src/valohai-tf2-quickstart

# Installing python dependencies by copying the requirements.txt to our workdir, upgrading pip and then installing our requirements
COPY requirements.txt .
RUN pip install --upgrade pip
RUN pip install --no-cache-dir -r requirements.txt
```

You can find the base image we're using on Docker Hub as [nvidia/cuda](https://hub.docker.com/r/nvidia/cuda).

> :exclamation::whale: Make sure you have registered a [Docker Hub account](https://hub.docker.com/) or have access to an [Azure Container Registry](https://docs.microsoft.com/en-us/azure/container-registry/).

Install the required tools 

Now we'll build your Docker Image and tag it with appropriately. Go to the command line, navigate to the folder where you Dockerfile then run the `docker build --tag myaccount/name:tag .` command like:

```bash
docker build --t drazend/valohai-tf2-quickstart:0.0.3 .
```

The last `.` just describes it should build the image based on the definitions on in this directory.

Next we'll push your image to the registry, so you can use outside of your own machine. First you'll need to login:

```bash
docker login --username=yourhubusername
```
_If you're logging in to an Azure Container Registry, you would use something like `docker login myregistry.azurecr.io`_

:fire: After you've succesfully logged, you can push your image with a simple `docker push myaccount/name:tag` so for example 

```bash
docker push drazend/valohai-tf2-quickstart:0.0.3
```

>:bulb: You can create private repositories on [Docker](https://docs.docker.com/docker-hub/repos/#private-repositories), if you don't want them to be publically accessible. Or you can use Azure Container Registry which stores and manages private Docker container images.

Once the Docker image has uploaded we can start using it by replacing the standard tensorflow-image with our new custom image in our `valohai.yaml`.

### Access Private Docker Repositories from Valohai

Organisations on Valohai can easily use private Docker Repositories from Docker Hub or Azure Container Registry.

>:key: First you'll need to create an access token that we'll use to permit Valohai to pull your private Docker Container Images. Follow the instructions for [Docker Hub](https://docs.docker.com/docker-hub/access-tokens/) or [Azure Container Registry](https://docs.microsoft.com/en-us/azure/container-registry/container-registry-auth-service-principal) to generate access credentials.

Once you have our credentials head on over to http://app.valohai.com and go manage your organisation settings (click on your name on the top right and select `Manage organisation-name`). Go to the registries tab and `Add new` entry. Here the name would be something like `docker.io/valohai/*` or `valohai.azurecr.io/*` and the username & password are the ones you've previously generated.

That's it! :tada::tada:

:fire: Now you can start using private Docker repositories in your Valohai executions. Just mark down in your `valohai.yaml` the new image you'd like to use. Make sure you use the full name like `docker.io/user/name:tag`.