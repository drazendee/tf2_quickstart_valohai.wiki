Valohai makes it easy to publish your model for online inference through a Kubernetes cluster. By default the cluster is hosted by Valohai but it can also be defined to be installed on your own environment and cluster.

In this tutorial we'll deploy the model using a [wsgi-specification](https://wsgi.readthedocs.io/en/latest/index.html) that describes how a web server communicates with web applications. We'll define the endpoint in our `valohai.yaml` and then write the code that will take an input (an image of a handwritten number) and use our MNIST predictor to predict what number is in the image.

Start by going to your `valohai.yaml` and at the bottom define a new endpoint. Usually you'll have one endpoint per prediction that you want to make.

- __name__: Give it a name like _digit-predict_. This is just used for you to identify the endpoint later on in the web UI etc.
- __description__: Not surpringly this is the description of your endpoint, like "predict digits from image inputs"
- __image__: This is the Docker Image you want to use, it should contain the libraries and tool you need to run your prediction service. 
- __wsgi__: Here you'll define what should the server execute. The format is filename:method
- __files__: When you go to deploy a model on Valohai you'll be presented with an option to provide files to it. In our case, we'll be passing it a model.h5 file that we've previously trained.
    - __name__: name of the file (for example "prediction model")
    - __description__: You guessed it, here you can describe what does the file you're looking for do.
    - __path__: where this model will be stored. We'll use this path to load it in our application.

> :bulb: As of right now, the deployments don't support private Docker image repositories, so you'll have to use a public image for this.

:shark: Add an endpoint to your `valohai.yaml` like below. Notice that we're using a custom built Docker image. Make sure this points to the image you published earlier. W

```yaml
---

- step:
    name: Train MNIST model
    image: tensorflow/tensorflow:2.0.1-gpu-py3
    command: python train.py {parameters}
    inputs:
      - name: my-mnist-dataset
        default: https://storage.googleapis.com/tensorflow/tf-keras-datasets/mnist.npz
    parameters:
     - name: epoch-num
       type: integer
       default: 5
     - name: learning-rate
       type: float
       default: 0.001
- endpoint:
    name: digit-predict
    description: predict digits from image inputs
    image: docker.io/myaccount/name:tag
    wsgi: predict:mypredictor
    files:
      - name: model
        description: Model output file from TensorFlow
        path: model.h5
```

Next we'll start creating a Python script that will do the prediction. We'll use the [werkzeug](https://www.palletsprojects.com/p/werkzeug/) WSGI utility library to help us creating our web app.

> :bulb: What if I don't want to use WSGI? In valohai.yaml you can also define a `server-command` and a `port` to run any Python script instead of defining `wsgi`. You can then run what you need, for example `server-command: python runmyserver.py`. You can run multiple server-commands by chaining them together like `server-command: dostuffandthings && python runmyserver.py`. See more details on [our docs](https://docs.valohai.com/valohai-yaml/endpoint/server-command/).

Create a new file called `predict.py` and start by creating a simple Hello World following the example from the [Werkzeug homepage](https://www.palletsprojects.com/p/werkzeug/)

```python
from werkzeug.wrappers import Request, Response

# Define the main function that Valohai will call to do the prediction
def mypredictor(environ, start_response):
    # Create a new response object
    response = Response("Hello world!") 
    # Send back our response
    return response(environ, start_response)

# We run this piece of code, if we're directly executing this file. This way we can locally test the functionality
if __name__ == "__main__":
    from werkzeug.serving import run_simple
    # Run a local server on port 5000. Once we get a request there execute the mypredictor function declared above
    run_simple("localhost", 8000, mypredictor)
```

Now you can test your app locally by running `python predict.py`. An :boom:__BAM__:boom: it failed saying it can't find werkzeug. That's because it's not installed in our environment by default, sp we'll need to install it with `pip install werkzeug`.

:fire: Now re-run `python predict.py` and you'll see a webserver starting. Navigate to http://localhost:8000/ to get your response.

### Read an image from the request

To do our predictions we'll need an image sent to our inference service. Our `predict.py` should read that image from the request it has received, pass it to our prediction and then respond with the predicted digit value. So lets write some magic :sparkles: to read the image that's sent to us. 

Define a new function called `read_input` that takes in the request object, before your `mypredictor` function.

```python
def read_input(request):
    # Ensure that we've received a file named 'image' through POST
    # If we have a valid request proceed, otherwise reeturn None
    if request.method == 'POST' and 'image' in request.files:
        photo = request.files['image']
        # Save file to memory
        in_memory_file = io.BytesIO()
        photo.save(in_memory_file)
        # Read the file bytes
        data = numpy.frombuffer(in_memory_file.getvalue(), dtype=numpy.uint8)
        # Use OpenCV to read read the image as grayscale
        img = cv2.imdecode(data, cv2.IMREAD_GRAYSCALE)
        # Resize the image to 28x28 with OpenCV
        img = cv2.resize(img, (28,28))
        return img

    return None
```

Now update your `mypredictor` function to use the new read_input function. Based on the value we get from read_input (the image or None) we send a different response.

```python
def mypredictor(environ, start_response):
    # Get the request object from the environment
    request = Request(environ)

    # Get the image file from our request
    inputfile = read_input(request)

    # If read_input didn't find a valid file
    if(inputfile is None) :
        response = Response("\nNo image", content_type='text/html')
        return response(environ, start_response)

    response = Response("\nWe got an image!") 
    return response(environ, start_response)
```

Run `python predict.py` to test your syntax locally before sending it to Valohai.

If you navigate to http://localhost:8000 you'll get a response that no image was sent to the service. Luckily there is a easy way to test if you're service is able to read the image file sent to it. You can do this either with [curl](https://curl.haxx.se/) or [Postman](https://www.postman.com/).

Here's an example of using curl to send a POST request with a file (7.png) to the server. Open a new Terminal/Shell and write the following command (while keeping your python running in the other window)
```bash
curl -X POST -F "image=@7.png" localhost:8000/
```

:boom:__BAM__:boom: another error. This time it's saying that `NameError: name 'io' is not defined'`. As were writing our `read_input` function we used `io` to read the bytes, `numpy` and [OpenCV](https://docs.opencv.org/master/d1/dfb/intro.html) to decode the image and resize it. We'll need to install the new packages with `pip install numpy opencv-python`. And then add the right imports on the top of our file.

```python
import io
import numpy
import cv2
```

### Use TensorFlow to predict the value
The last part we'll need to edit in our code is the actual TensorFlow prediction. 

Based on the TensorFlow 2 Documentation, we'll need to use [models.load](https://www.tensorflow.org/api_docs/python/tf/keras/models/load_model) to load the model we created earlier and then pass our image to [model.predict_classes](https://www.tensorflow.org/api_docs/python/tf/keras/Sequential?version=nightly#predict_classes) which will return us the predicted class.

:arrow_down::page_facing_up:To test the model locally we'll need to download a `model.h5` file from the outputs of one of your previous app.valohai.com executions. Go the web UI, navigate to a execution and from the outputs download a model.h5 and move it to the same folder as `predict.py`.

Now in your `predict.py` add `import tensorflow as tf` at the top of your file.

After that load your model at the beginning of the file, before going into the definition of the read_input and mypredictor functions.

```python
    # Load our model
    model_path = 'model.h5'
    new_model = tf.keras.models.load_model(model_path)
```

Then lets start editing `mypredictor` to predict values. Add the following lines after checking for `inputfile is None` and before creating the Response.

```python
    # Use our model to predict the class of the file sent over a form.
    # We're reshaping the model as our model is expecting 3 dimensions (with the first one describing the number of images)
    prediction = new_model.predict_classes(inputfile.reshape(1,28,28))
```

Now that we have our prediction we can send a response with the predicted digit. We'll do this by sending a JSON response, so go add on top of your file `import json` and then replace your current response with

```python
    # Generate a JSON output with the prediction
    json_response = json.dumps("{Predicted_Digit: %s}" % prediction[0])

    # Send a response back with the prediction
    response = Response(json_response, content_type='application/json') 
    return response(environ, start_response)
```

Now you can run your curl command again and you'll get a JSON response with the predicted class! :sparkles::sparkles:

### Upload a deployment to Valohai
To get your new prediction service is really easy - you'll just need to push the new changes to your code repository, or run a `--adhoc` execution and upload the files from your working directory to Valohai.

>:exclamation::whale: __Make sure your Docker container is ready__. In the previous section of this tutorial we created a custom Docker container and pushed it to the repository. Then in our YAML we told the deployment endpoint to use that Docker Image - but as it is right now our execution on Valohai will fail :boom:
>
> As you know we did a couple of `pip install` commands and got new dependencies in our predict.py code. These packages are not in our Docker image currently. How do we get them there? Simple. Update the `requirements.txt` that your Dockerfile is using with the new libraries we need:
>
> ```requirements.txt
> tensorflow-gpu==2.0.1-gpu-py3
> numpy
> werkzeug==0.16.1
> opencv-python==4.2.0.32
> pillow
>```
> We'll also need to update the Dockerfile to install some additional libraries on the container image. In your `Dockerfile` update the apt install with new packages needed to run code
>
>```Dockerfile
># Install lower level dependencies
># Run newest updates, install python etc.
>RUN apt-get update --fix-missing && \
>    apt-get install -y curl python3 python3-pip && \
>    update-alternatives --install /usr/bin/python python /usr/bin/python3 10 && \
>    update-alternatives --install /usr/bin/pip pip /usr/bin/pip3 10 && \
>    apt install -y libsm6 libxext6 libxrender-dev && \
>    apt-get clean && \
>    apt-get autoremove && \
>    rm -rf /var/lib/apt/lists/*
>```
> Then just run again `docker build --t myaccount/name:tag .` and `docker push myaccount/name:tag` to get a new version to your repository.
> > :bulb: You might want to change the tag for this new version, so put it as `myaccount/name:0.0.2` for example
>
> Now just update your `valohai.yaml` with the new name:tag of the image to use for the endpoint, so it knows to use a Docker image with all the required libraries.

If you project is connected to a repository you can go and click `Fetch repository` in the web ui. Or if you haven't connected to a repo yet (or you just want to) use `vh exec run --adhoc train` to upload your new files.

Go to http://app.valohai.com, navigate to your project and the Deployment-tab. There create a new deployment with the name of your choice (_valohai-tf2-quickstart_ for example) and leave the cluster as Default.

> :bulb: Read more about [Deployments in our docs](https://docs.valohai.com/core-concepts/deployments/).

Now create a new version for your deployment. Here you'll see that it pulled information from your YAML to show what kind of endpoints you have and what kind of files you need to upload for them.

:shark: Click the `checkbox` to enable `digit-predict` and from the dropdown select your latest `model.h5`. Then click create version and let the magic happen :sparkles::sparkles: 

You'll see that Valohai will start by pulling your custom Docker Image, building the image and then pushing it to the Kubernetes cluster. After it's pushed you'll see it starting up (Pending) and once it's at 100% Available you can start using your online inference!

> :cry: I got a `Bad Gateway 500` error. That usually means there is some issue with your code. Make sure it's running correctly on your own machine, debug any issues and make sure you've define your custom Docker container properly in your `valohai.yaml`

:fire: Now you can click on the link and you'll see the familiar "No Image" response. To test a deployment with an image you can click the "Test Deployment" button and then select your endpoint, set a POST request and add a field __image__ with the sample image file.

And tada, you got your response back! :tada::tada: Now pat yourself on the back. __Job. Well. Done.__ :sparkles::shark::sparkles::shark::sparkles:

> :bulb: What if I want to do batch inference and evaluate a set of files at the same time, and maybe we only do it once a week? I don't want to run a whole Kubernetes cluster for that. Have no fear - for that purpose the recomended approach is to create a new `step` in your `valohai.yaml` and create a new python file that takes all the inputs (like the MNIST data), runs predictions and outputs them (like the model.h5).