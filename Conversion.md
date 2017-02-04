<!--
Copyright 2017 Yahoo Inc.
Licensed under the terms of the Apache 2.0 license.
Please see LICENSE file in the project root for terms.
-->
## Conversion Guide

The process of converting an existing TensorFlow application is fairly simple.  
We have included several sample TensorFlow applications in repo to 
illustrate the conversion steps. 
- [MNIST](../blob/master/examples/mnist)
- [CIFAR10](../blob/master/examples/cifar10)
- [ImageNet/Inception](../blob/master/examples/imagenet/inception)
- [ImageNet/Inception (using TF-Slim)](../blob/master/examples/slim)

We highlight the main points here.

### 1. Add PySpark and TensorFlowOnSpark imports

Every TensorFlow application will have a file containing a `main()` function and a call to `tf.app.run()`.  
In that file, please add the following imports:


```python
from pyspark.context import SparkContext
from pyspark.conf import SparkConf
from com.yahoo.ml.tf import TFCluster, TFNode
from datetime import datetime
```

### 2. Replace the main() function with `main_fun(argv, ctx)`

Replace the 'main()' line with `main_fun(argv, ctx)`, since we'll use the two arguments later.  The `argv` parameter will contain a full copy of the arguments supplied at the PySpark command line, while the `ctx` parameter will contain node metadata, like `job_name` and `task_id`.  Also, make sure that the `import tensorflow as tf` occurs within this function, since this will be executed/imported on the executors.  And, if there are any functions used by the main function, ensure that it's defined inside the `main_fun` block.

```python
# def main():
def main_fun(argv, ctx)
  import tensorflow as tf
```

### 3. Replace the tf.app.run() method to launch TensorFlowOnSpark cluster

The is the line starts the TensorFlow main method.  Replace it with the following code to set up PySpark and launch TensorFlow on the executors.  Note that we're using `argparse` here mostly because the `tf.app.FLAGS` mechanism is currently unsupported, and we're on the Spark driver at this point.

```python
if __name__ == '__main__':
    # tf.app.run()
    import argparse
    parser = argparse.ArgumentParser()
    parser.add_argument("--tensorboard", help="launch tensorboard process", action="store_true")
    args, rem = parser.parse_known_args()

    sc = SparkContext(conf=SparkConf().setAppName("your_app_name"))
    num_executors = int(sc._conf.get("spark.executor.instances"))
    num_ps = 1
    tensorboard = True

    cluster = TFCluster.reserve(sc, num_executors, num_ps, tensorboard, TFCluster.InputMode.TENSORFLOW)
    cluster.start(main_fun, sys.argv)
    cluster.shutdown()
```

### 4. Replace the tf.train.Server() with 'TFNode.start_cluster_server()'

In distributed TensorFlow apps, there is typically that extracts the addresses for the `ps` and `worker` nodes from the command line args, creates a cluster spec, and then starts the TensorFlow server.  Replace these lines as follows.

```python
    # ps_hosts = FLAGS.ps_hosts.split(',')
    # worker_hosts = FLAGS.worker_hosts.split(',')
    # tf.logging.info('PS hosts are: %s' % ps_hosts)
    # tf.logging.info('Worker hosts are: %s' % worker_hosts)
    # cluster_spec = tf.train.ClusterSpec({'ps': ps_hosts, 'worker': worker_hosts})
    # server = tf.train.Server( {'ps': ps_hosts, 'worker': worker_hosts},
    #    job_name=FLAGS.job_name, task_index=FLAGS.task_id)
    cluster_spec, server = TFNode.start_cluster_server(ctx, FLAGS.num_gpus, FLAGS.rdma)
```

### 5. Add TensorFlowOnSpark-specific arguments

Since most TensorFlow examples use the `tf.app.FLAGS` mechanism, we leverage it here to parse our TensorFlowOnSpark-specific arguments (on the executor-side) for consistency.  If your application uses another mechanism, just add these two arguments accordingly.

```python
tf.app.flags.DEFINE_integer('num_gpus', 1, 'Number of GPUs per node.')
tf.app.flags.DEFINE_boolean('rdma', False, 'Use RDMA between GPUs')
```

Note: while these are required for the `TFNode.start_cluster_server()` function, your code must still be written specifically to leverage multiple GPUs (e.g. see the "tower" pattern in the CIFAR-10 example).

### 6. Enable TensorBoard

Finally, if using TensorBoard, we need to ensure that the summaries are saved to the local disk of the "chief" worker (by convention "worker:0"), since TensorBoard currently cannot read directly from HDFS.  Locate the `tf.train.Supervisor()` call, and add a custom `summary_writer` as follows.  Note: the tensorboard process will looking in this specific directory by convention, so do not change the path.

```python
  summary_writer = tf.train.SummaryWriter("tensorboard_%d" %(ctx.worker_num), graph=tf.get_default_graph())
  sv = tf.train.Supervisor(is_chief=is_chief,
                           logdir=FLAGS.train_dir,
                           init_op=init_op,
                           summary_op=None,
                           global_step=global_step,
                             summary_writer=summary_writer,
                             saver=saver,
                             save_model_secs=FLAGS.save_interval_secs)
```

### 7. Try it out

Using a similar PySpark command as above, you should be now able to launch your job on the grid.


## For more information

* [TensorFlow website](http://tensorflow.org)
* [TensorFlow whitepaper](http://download.tensorflow.org/paper/whitepaper2015.pdf)
* [TensorFlow MOOC on Udacity] (https://www.udacity.com/course/deep-learning--ud730)

## License

The use and distribution terms for this software are covered by the Apache 2.0 license.
See [LICENSE](LICENSE) file for terms.
