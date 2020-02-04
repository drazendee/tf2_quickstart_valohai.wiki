Now that we've succesfully ran a Hello World on Valohai, we can proceed to the next stage and implementing the TensorFlow 2 Quickstart.

> This quickstart is using the MNIST data set and training a neural network to classify images. Long story short, we're looking to input the MNIST dataset, train the model to recognize the hardwriten digits and evaluate the accuracy of the model.

:arrow_right: Head on over to the [TensorFlow 2 Quickstart](https://www.tensorflow.org/tutorials/quickstart/beginner)-tutorial and replace your `train.py` with the code from the tutorial.

:fire: Once you're done, you can run your new training on Valohai with `vh exec run --adhoc train` (or whatever the name of your step is).

:fire: Run `vh exec watch 2` to see the logs of your second execution or go to app.valohai.com to see your execution and its logs.

You'll see in the logs that the sample runs through 5 epochs to train the model, and it's showing the loss and accuracy of each epoch in the logs. We'll talk about visualising these metrics in the next part of this tutorial.

### But wait.. where is the trained model? :scream_cat:

So you just ran your model, trained a beautiful handwritten digit classifier but the model is nowhere to be found.

To output a model in Valohai, or actually, to output files in Valohai you'll need to write them to the output directory. Once the execution is done, Valohai will save the outputted files to a cloud storage.

> :bulb: Valohai will upload all the files from outputs at the end of an execution, even if your code crashes or the execution is stopped.

You'll need to get the location of the output directory and save your file there.

First `import os` in your train.py, so we can access the OS functionality, like getting paths and environment variables.

:shark: Then create a new variable to store the Valohai output file 

```python
# Get the output path from the Valohai machines environment variables
output_path = os.getenv('VH_OUTPUTS_DIR')
```

At the bottom of your file call model.save to save the model's architecture, weights and training in a single file, as described in the [TensorFlow documentation](https://www.tensorflow.org/tutorials/keras/save_and_load#save_the_entire_model).

```python
# Save our file to that directory as model.h5
model.save(os.path.join(output_path, 'model.h5'))
```

:fire: Save your file and run `vh exec run --adhoc train` again to start another execution and output your model. You'll see that the model appears in the outputs tab at http://app.valohai.com

> :cloud: By default the outputs are saved in a Valohai owned Amazon S3 Bucket - it's saved in a location that only you can access. Check out our guides on docs.valohai.com to see how to add your own storage accounts and save the outputs there ([Azure](https://docs.valohai.com/guides/private-azure-storage/), [AWS](https://docs.valohai.com/guides/private-s3-bucket/), [Google](https://docs.valohai.com/guides/private-gcp-bucket/))

In this example, we've outputted the trained model, but you can output whatever files you want. It could be for example graphs, confusion matrixes, labeled data, csv files or images like in our [Darknet sample](https://github.com/valohai/darknet-example).

> :bulb: In some cases you might want to save checkpoints or orther artifacts mid-execution, instead of waiting till the end of the execution to get the files to your cloud storage. To upload files mid-execution you just need to set them as read-only files, and signal to Valohai that you want the files uploaded to the cloud storage immediately. Read more about [Live Outputs in our docs](https://docs.valohai.com/executions/live-outputs).