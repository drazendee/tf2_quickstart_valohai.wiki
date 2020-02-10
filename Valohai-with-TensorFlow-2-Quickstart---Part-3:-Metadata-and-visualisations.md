We now have a couple of executions ran inside our project. Valohai will keep track of the input data used, the commands, the code version, the environment you ran it on and other key general metadata. In addition, you might have other metrics you want to keep track of, and use to compare your models. That's where Valohai metadata comes in.

Valohai picks up metadata from your logs and allows you to use it filter executions, compare models and visualise said metadata.

Everything that you output as [JSON](https://www.json.org/json-en.html) is picked up by Valohai as metadata, and then you can choose what you do with it.

> :bulb: You might remember that the TensorFlow 2 Quickstart is already logging the accuracy and loss of each epoch, as it executes them. Valohai isn't picking these up as metadata because it's outputted in the logs just like any other information. For Valohai to understand that this is metadata you want to collect, you need to output JSON.

In our TensorFlow 2 quickstart, we want to log the accuracy and loss of each epoch as they complete. So what we'll need to do is create a function that outputs those values every time an epoch completes.

Lets start by editing our `train.py` and at the top of the file `import json`.

The [TensorFlow documentation describes the LambdaCallback](https://www.tensorflow.org/api_docs/python/tf/keras/callbacks/LambdaCallback), which allows us to create simple, custom callbacks once each epoch ends (on_epoch_end).

Create a new LambdaCallback function to call a function called `logMetadata` at the end of each epoch.
```python
metadataCallback = tf.keras.callbacks.LambdaCallback(on_epoch_end=logMetadata)
```

:shark: Next we'll create said `logMetadata` function in which we'll output the metadata values we want to track. :exclamation: Make sure you place the function before your metadataCallback, so it's defined before you call it. Otherwise you're not gonna have a good time...you'll get an error, that's what I mean.

```python
# A function to write JSON to our output logs with the epoch number with the loss and accuracy from each run.
def logMetadata(epoch, logs):
    print()
    print(json.dumps({
        'epoch': epoch,
        'loss': str(logs['loss']),
        'acc': str(logs['accuracy']),
    }))
```

> :bulb: Did you notice that we executed an empty print() before printing our JSON? We do this to ensure that the metadata JSON appears always on a newline, so Valohai can identify it. Otherwise your metadata output might appear on the same as the previous log and Valohai won't know that it's metadata you want to track.

The last thing to do is start using the `metadataCallback` in our model.fit and [according to the example on TensorFlow documentation](https://www.tensorflow.org/api_docs/python/tf/keras/callbacks/LambdaCallback#example).

Update your `model.fit`to the following:
```python
model.fit(x_train, y_train, epochs=5, callbacks=[metadataCallback])
```

:fire: You can now save your file and run a new execution with `vh exec run --adhoc train` and visualize your data on the Metadata tab of the execution :tada::tada:

> :bulb: Remember that you can output whatever you want as metadata, as long as you can output it as JSON, we'll save it. You might for example write metadata to track different methods you've tried in your executions.

On the Metadata tab you'll be able to see your metadata as a Time Series or a Scatter Plot graph. As in this tutorial, we're using outputting the accuracy and loss of each epoch, you can select `epoc`as the value to plot on the X-axis and select both `acc` and `loss` on the Y-axis, to see the values visualized on the Time Series graph.

![Metadata in graph](https://github.com/DrazenDodik/tf2_quickstart_valohai/blob/master/resources/img/metadata.png?raw=true)

> :arrow_right: Are you looking to use TensorBoard with Valohai? Check out our [tutorial on TensorBoard + Valohai](https://blog.valohai.com/tensorboard-tutorial).

You can also view this metadata in your Executions-view, so you can easily filter and compare your different executions. Go to your Projects Executions-tab and above open the "Show columns" selection, on the right side above the table. You can these select to show the `acc` and `loss` metadata, so easily compare models that export this metadata.

![Execution table with metadata](https://github.com/DrazenDodik/tf2_quickstart_valohai/blob/master/resources/img/execution_metadata.png?raw=true)

> :bulb: You might have noticed that the table on the Executions view is showing you the latest value from the metadata. If you'd like to have it show something else, like the best accuracy or the results of your `model.evaluate` you can just do a `json.dumps` at the end of the execution and Valohai will pick it up as the latest value.

> :bulb: In some cases, you might also want to tag your executions, to be able to easily find for example that one that is currently in production. You can do that by going to the execution's Details-view and add a tag at the bottom of the list. Now if you look the table with all your executions, you'll see a blue tag on one of them, so you can easily find it later.