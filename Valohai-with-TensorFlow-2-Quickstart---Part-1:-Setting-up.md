In this tutorial we'll bring the TensorFlow 2 quickstart to Valohai, taking advantage of Valohai versioned experiments, data inputs, outputs and exporting metadata to easily track & compare your models.

You can use Valohai through the [UI](http://app.valohai.com), using our [command-line tools](https://docs.valohai.com/valohai-cli/) or by calling the [APIs](https://app.valohai.com/api/docs/) from your pipelines. This tutorial will focus on using the Valohai commandline tools.

## Creating a project on app.valohai.com

:arrow_right: Start by creating an account at http://app.valohai.com.

![Create a new Project on Valohai](https://github.com/DrazenDodik/tf2_quickstart_valohai/blob/master/resources/img/createProject.png?raw=trueg)

Once you've logged in, click the "Create new project" button.
* __Project name:__ Choose your project name, for example valohai-tf2-quickstart
* __Description:__ TensorFlow 2 Quickstart with Valohai
* __Ownership:__ Select your username. We'll talk more about ownership later, but this could be for example your organization or team, with whom you'd like to share the project.

> :bulb: You can also create the project from the command-line or through the APIs.

## Using Valohai through the CLI

> :exclamation: Before continuing, __make sure you have Python3 (and pip3) installed__. Run for python3 --version on the command-line/terminal to check your Python version and use the Windows Installer or Homebrew (`brew install python3`) to install Pythong 3 if needed.

:open_file_folder: Create a new folder (valohai-tf2-quickstart), where we will store all the files related to the quickstart. This way, it'll be easier to keep track and later remove the files, when you no longed need them.

:snake: Navigate inside the folder and create an isolated Python virtual environment, where we will install the valohai-cli tools and other libraries needed.

```bash
python3 -m virtualenv .venv
source .venv/bin/activate
```

* Install Valohai CLI in your virtual environment with `pip install valohai-cli`
* Login to the Valohai command-line tools with `vh login`

Hooray, you now have a virtual environment with valohai-cli tools installed! :tada:

Next, lets run our first experiment.

## Create your first Valohai project

We'll start by creating a simple Hello World, to ensure that everything works smoothly. Create a new file called `train.py` with your favorite editor (VS Code, Emacs, Nano, Vim etc.) and inside it add `print('hello world!')`. Make sure this file is saved in the folder you previously created.

Now lets move back to the command-line.

### Initialize your Valohai project
We'll initialize a Valohai project in your folder, select which command to run and what container to use.

Inside the _valohai-tf2-quickstart_ folder, initialize a new Valohai project with `vh init`

* :open_file_folder: First confirm that you're in the right folder. Type `y` press enter to continue.
* :snake: Valohai has looked through the folder and found a file called `train.py` which we just created. You can confirm that this is the command you want to run by writing `1` and hitting enter.
    * > If you had multiple files in this folder, it would give you options to select from but because now our folder has only one file that Valohai is expecting to the be the command to run, it's suggesting just `python train.py`. You could also write a custom command here and hit enter, if none of the options are correct.
* Confirm your selection with `y`
* :whale: Now it's asking you to select a Docker image to use. As you can see, it's already suggesting some images but you can always use another image.
     * You can also [create own Docker images](https://docs.valohai.com/guides/build-docker-image/) that contain all the libraries and tools you need for your experiments
        * Valohai can access public Docker images but it can also host private images on Docker Hub or Azure Container Registry, if you provide the right credentials in your organisation settings.
    * Go to Docker Hub and find the newest TensorFlow image...or if you're feeling lazy just use `tensorflow/tensorflow:2.0.1-gpu-py3`.
* Confirm your selection with `y`

> :bulb: Note that depending on your TensorFlow version, some of the commands and keys might differ. This tutorial is designed for the image 2.0.1

Now you'll see a preview of the Valohai.yaml file. This file contains all the configuration needed to run your experiments on Valohai. You'll see the information we provided so far, and some commented lines...we'll come back to those later on.

:arrow_right: This file is saved as `valohai.yaml` You can always go and edit the file, make changes and upload them to Valohai.

* Select `y` to confirm the generated file
* Now Valohai asks you, which project should this be associated with. You can create a new project (C) or link to an existing one (L). As we created our project already in the web UI, we can select `L`
* Next you'll see a list of your projects, select the one you created and tadaa, your project has been created! :tada::sparkles:

:fire: To run your project you can write `vh exec run --adhoc execute` which translates to _Valohai, execute a new run called 'execute' and run it as an adhoc run.
* `--adhoc` means that you don't have a code repository (like GitHub) but rather want to upload the files from this folder and run them on Valohai. 
* Where does the name `execute` of the run come from? It comes from our `valohai.yaml` from our step name. And instead of making us write the whole line `Execute python train.py`, it accepts `execute` as there is only one step starting with _execute_.
* You can also include `--watch`, to get the execution logs to your command-line.

>:bulb: A good idea, is to go open your `valohai.yaml` file and edit the step name `Execute python train.py` to be more descriptive to what we're doing. You might want to call it `Train MNIST model` for example.
>
> Then you would run your experiment with `vh execute run --adhoc train`

You can now see your execution on [app.valohai.com](http://app.valohai.com) under your project.

Look at you, running experiments on Valohai. Congratulations! :tada::tada: Pat yourself on the back for a job well done :clap::clap:

> :cloud::cloud: You'll notice that these executions ran on a Microsoft Azure NC6 machine. That's where we run executions on by default. Once you start using Valohai, we can setup the executions to run on your machines on AWS, GCP or some other datacenter (or a set of machines you have locally).
>
> You can also have multiple environments in different clouds setup, so you can define per project (or execution) which environment you want to run.

### What's this YAML-file you speak about:question::question:

The YAML-file that was generated for us contains the configuration of our Valohai project. You'll find inside it a single step, called _Train MNIST model_ with it's Docker image and the command to run (`python train.py`).

In Valohai, you create steps for different operations or workload types. You could have steps for data anonymization, feature extraction, training your model, batch inference, model evaluation etc. It's essentially, what you want to run on Valohai.

You can read more about the valohai.yaml config file on [our docs](https://docs.valohai.com/valohai-yaml/).

> :bulb: Remember that YAML is a bit fussy about indentation, so when you edit your file make sure you have the right ammount of spaces to structure the contents.

### :rotating_light:A word on code repositories:rotating_light:
One advantage of Valohai is reproducability. The fact that you can go back any execution you've ran, see the input data, parameters, metadata, code version and the ouputs. 

In this tutorial we'll be primarily doing `--adhoc` runs which skip the need for pushing a new version of your code to the repository and then fetching it to Valohai. However, this will not keep track of the code versions.

Make sure that you create a repository (GitHub, GitLab, BitBucket etc.) where you store your code. Then just like you normally would, do commits and push new changes there. Every time you then run a execution on Valohai, it will keep track of which commit version was used, so you can easily reference and access it (instead of playing around with offline file versions)

So, maybe create that repo now? Or feel free to proceed with the tutorial as is. By default all the steps will do a `--adhoc` execution, so you're not required to have a repository to complete to the tutorial but it's definitely a good practice. And remember then instead of running `--adhoc` run your git commands to push a new version and then fetch it in Valohai to run a execution with the new code.