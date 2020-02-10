As you start running your experiments and trying different combinations, you'll soon wish there is a way to pass values like the `learning rate` to your code, without changing the code, allowing you quickly to experiment with different values. Have no fear, we can do that! :tada:

In your `valohai.yaml`you can define parameters that you want to pass to your code. You can then pass these for example on the command-line when you run your executions or in the web UI.

For this tutorial, we'll learn how to pass `epoch_num` and `learning_rate` as parameters to our code, so we can experiment with different values easily.

Start by opening your `valohai.yaml` and uncomment the lines under `parameters`. 

:shark: Now edit your `valohai.yaml` file to define two parameters: epoch as an integer and learning_rate as a float. You'll also need to update the command and let it know that you might be passing in parameters.

```yaml
---

- step:
    name: Train MNIST model
    image: tensorflow/tensorflow:2.0.1-gpu-py3
    command: python train.py {parameters}
    #inputs:
    #  - name: example-input
    #    default: https://example.com/
    parameters:
     - name: epoch_num
       type: integer
       default: 5
     - name: learning_rate
       type: float
       default: 0.001
```

That's it - now Valohai knows that it might have parameters coming its way, and if there are none it will use the default values provided above.

:shark: Next we'll need to go to our `train.py` and use these parameters in our code. We'll need to first parse the arguments passed to the code and then use these two new parameters.

We'll use [argparse from the Python Standard Library](https://docs.python.org/3/library/argparse.html) to parse the arguments.

Start by adding `import argparse` to `train.py` and then create a new function:

```python
def getArgs():
    # Initialize the ArgumentParser
    parser = argparse.ArgumentParser()
    # Define two arguments that it should parse
    parser.add_argument('--epoch-num', type=int, default=5)
    parser.add_argument('--learning-rate', type=float, default=0.001)

    # Now run the parser that will return us the arguments and their values and store in our variable args
    args = parser.parse_args()

    # Return the parsed arguments
    return args
```

Now call our new function in the beginning of our file, for example after defining the functions.

```python
    # Call our newly created getArgs() function and store the parsed arguments in a variable args. We can later access the values through it, for example args.learning_rate
    args = getArgs()
```

Now that we've parsed our values, we can start using them. Lets first update the simpler one: `epoch_num` by updating our `model.fit` to use the parameter value of epoch, rather than the fixed number 5.

```python
    model.fit(x_train, y_train, epochs=args.epoch_num, callbacks=[metadataCallback])
```

Now we'll also need to use the `learning_rate` parameter, which is passed to the Keras optimizer. In the TensorFlow 2 Quickstart we can see that it's using an optimizer that implements the Adam algorithm as stated in our code with `model.compile(optimizer='adam', loss='sparse_categorical_crossentropy', metrics=['accuracy'])`

According to the [Tensorflow 2 documentation for the Adam optimizer](https://www.tensorflow.org/api_docs/python/tf/keras/optimizers/Adam) we can pass the learning rate in the initialization of the optimizer. This means that we'll need to update our `model.compile` to be the following:

```python
   model.compile(optimizer=tf.keras.optimizers.Adam(learning_rate=args.learning_rate),
                loss='sparse_categorical_crossentropy',
                metrics=['accuracy'])
```

> :exclamation: In older version of TensorFlow the learning rate parameter is called `lr` instead of learning_rate. As stated on the documentation _"lr is included for backward compatibility, recommended to use learning_rate instead."_

:fire: That's it! Now lets run our new execution and pass in some parameters. You can run for example `vh exec run --adhoc train --learning_rate=0.1 --epoch_num=10` Now you'll notice that your execution with run with 10 epochs and a set learning_rate.

### Using Tasks do to a parameter sweep

Tasks are a collection of related executions. For example when doing Hyperparameter optimization, you could create a Task to run several executions in parallel and find the most optimal hyperparameters.

In our sample, we'll do a simple version where we will run a Task with different values for epoch_num and learning_rate to find the most optimal values.

> :bulb: By default you're not allowed to create a Task unless your project is connected to a code repository. But now as we have ran some experiments we can use them and the --adhoc files to generate a Task for us.

In the [web UI](http://app.valohai.com) open your latest execution and click on the _Task_ button on the right side. This will use your execution as a base for a new Task.

Now you'll see the configuration page, which is essentially generated from the .yaml file and our organisation settings.

Scroll down to the parameters section and select multiple values for `epoch_num` and try it with for example 3 new values (for example 3, 5, 10). Remember to write one value per line here.

For `learning_rate` select for example linear values with start 0.001, end 0.2 and step 0.05, which results in 4 values.

Now at the bottom of the page you'll see on the right side that this configuration will create a total of 12 executions (3 epoch_num configurations x 4 learning_rate configurations).

:fire: Press _Create Task_ and admire the magic.

You'll see 12 new executions start, each starting as gray (queued), turning blue (executing) and green (completed) as they are executed. You can go inside any of these and see that they look just like normal Executions.

In your executions list you'll now see 12 new executions appear, and you'll noticed in their name that they're marked with `!1` meaning they belong to Task number 1, which you can view in the _Tasks_ tab. In there you can also view the Metadata of the Task to visualize the results from each execution.
