Next we'll learn how to pass input data to our Valohai executions. These could be for example your training data set, labels etc. They can come either from a public address or from your private (cloud) storage.

The TensorFlow 2 Quickstart for beginners uses tf.keras.datasets.mnist to download the MNIST dataset. What we want to do is provide a custom input data source that contains the same MNIST dataset.

The MNIST dataset can be downloaded for example from `https://storage.googleapis.com/tensorflow/tf-keras-datasets/mnist.npz`, where actually the TensorFlow 2 Quickstart is also downloading it from.

:shark: We'll start from `valohai.yaml` where you can uncomment the `inputs` section and define our new input data:

```yaml
---

- step:
    name: Train MNIST model
    image: tensorflow/tensorflow:1.15.2-gpu-py3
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
```
Now in our code to access that .npz package we can find it as `my-mnist-dataset/mnist.npz`.

:shark: Lets go back to our `train.py` and start by adding `import numpy` and then defining our Valohai input path, that will store all the inputs Valohai has downloaded as per the configuration in `valohai.yaml`

Under your `output_path` variable definition, add the `input_path` in the same way by finding the value from the environment variables. Then define a variable that will contain the path to our input .npz file

```python
# Get the path to the folder where Valohai inputs are
input_path = os.getenv('VH_INPUTS_DIR')
# Get the file path of our MNIST dataset that we defined in our YAML
mnist_file_path = os.path.join(input_path, 'my-mnist-dataset/mnist.npz')
```

You can now remove the two lines that load up the sample MNIST Data:
```python
mnist = tf.keras.datasets.mnist
```

and
```python
(x_train, y_train), (x_test, y_test) = mnist.load_data()
```


:shark: The TensorFlow 2 Quickstart parses the MNIST data with it's own function `(x_train, y_train), (x_test, y_test) = mnist.load_data()` but as we've just downloaded the file, we'll use numpy to load the file and define the train and test datas.

```python
with numpy.load(mnist_file_path, allow_pickle=True) as f:
    x_train, y_train = f['x_train'], f['y_train']
    x_test, y_test = f['x_test'], f['y_test']
```

:fire: Now you can run your new execution with `vh exec run --adhoc train --learning-rate=0.1 --epoch-num=10` and you'll see... the exactly same results. What gives? 

We actually didn't change anything else except define the input path and load our data from there, so the results shouldn't even change. However, you'll see on the details page the input we defined. And if you look at the logs, you'll notice that it's downloading the dataset from the valohai/inputs.

> :bulb: In our sample we referenced to a public dataset through HTTPS but you can also reference your own files for example from Azure Storage, AWS S3 Buckets, Google Cloud Storage etc.

:exclamation: Remember: Valohai, by design, doesn't take a copy of your data and store it. We keep track of the input data that you defined, so you can later on easily reproduce your steps, but it's up to you do proper data versioning and ensure that data source still exists.

:sparkles: Valohai will make sure you're aware of changes in your input data. :sparkles: Imagine you running your experiments and referencing to an input data source as you do your experiments - then one day someone changes the dataset without telling you :scream: Now you're getting suddenly different results for your experiments. Valohai will actually create an alert for that execution if it noticed changes in the dataset you're referencing to (by comparing the checksums and metadata of the file). This way you won't get those nasty surprises.

### Clean data and image cache from worker machines

As you run your experiments, your Valohai executions are queued for different worker machines that run your experiments. Sometimes you get to run on the same machine as before, and the machine dataset already downloaded in it's cache and can use that dataset, skipping downloading and making it faster.

Except that sometimes, you don't want that :grimacing: You want to make sure that your execution downloads a fresh dataset and/or a fresh Docker image. No worries, we got you. :shark:

You can define environment variables in the [web UI](https://app.valohai.com) or in your YAML file to instruct the worker machines to clear the cache. Just define a variable `VH_NO_DATA_CACHE` and/or `VH_NO_IMAGE_CACHE` to `true` and Valohai will obey. Read more about [environment variables in our docs](https://docs.valohai.com/valohai-yaml/step-environment-variables/#special-environment-variables).
