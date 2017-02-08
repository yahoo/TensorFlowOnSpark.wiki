## Running TensorFlowOnSpark Locally 

### 1. Clone TensorFlowOnOnSpark code.

```
git clone --recurse-submodules https://github.com/yahoo/TensorFlowOnSpark.git
cd TensorFlowOnSpark
git submodule init
git submodule update --force
git submodule foreach --recursive git clean -dfx

export TFoS_HOME=$(pwd)
pushd src
zip -r ../tfspark.zip *
popd
```

### 2. Install Hadoop and Spark

Installl Apache Hadoop 2.6 per http://hadoop.apache.org/releases.html, and 
install Apache Spark 1.6.0 per instruction at http://spark.apache.org/downloads.html.

```
${TFoS_HOME}/scripts/local-setup-hadoop.sh
export HADOOP_HOME=$(pwd)/hadoop-2.6.4
export PATH=${HADOOP_HOME}/bin:${PATH}
${TFoS_HOME}/scripts/local-setup-spark.sh
export SPARK_HOME=$(pwd)/spark-1.6.0-bin-hadoop2.6
export PATH=${SPARK_HOME}/bin:${PATH}
```


### 3. Installing TensorFlow


Please build and install TensorFlow per [instruction](https://www.tensorflow.org/get_started/os_setup#installing_from_sources).

```
pushd ${TFoS_HOME}/tensorflow

./configure

bazel build -c opt //tensorflow/tools/pip_package:build_pip_package
bazel-bin/tensorflow/tools/pip_package/build_pip_package /tmp/tensorflow_pkg

# The name of the .whl file will depend on your platform.
sudo pip install /tmp/tensorflow_pkg/tensorflow-0.12.1-py2-none-any.whl

popd
```

During TensorFlow configuration, please accept almost all default settings except:
```
Do you wish to build TensorFlow with Hadoop File System support? [y/N] Y
```


Test TensorFlow:
```
python ${TFoS_HOME}/tensorflow/tensorflow/examples/tutorials/mnist/mnist_with_summaries.py --data_dir ${TFoS_HOME}/mnist
```


### 4. Download/zip the MNIST dataset

    mkdir ${TFoS_HOME}/mnist
    pushd ${TFoS_HOME}/mnist 
    curl -O "http://yann.lecun.com/exdb/mnist/train-images-idx3-ubyte.gz"
    curl -O "http://yann.lecun.com/exdb/mnist/train-labels-idx1-ubyte.gz"
    curl -O "http://yann.lecun.com/exdb/mnist/t10k-images-idx3-ubyte.gz"
    curl -O "http://yann.lecun.com/exdb/mnist/t10k-labels-idx1-ubyte.gz"
    popd 

### 5. Convert the MNIST zip files into HDFS files

    # save images and labels as CSV files
    ${SPARK_HOME}/bin/spark-submit \
    --master local[2] \
    ${TFoS_HOME}/examples/mnist/mnist_data_setup.py \
    --output mnist/csv \
    --format csv

### 6. Launch [standalone Spark cluster](http://spark.apache.org/docs/latest/spark-standalone.html)

Start master:
```
${SPARK_HOME}/sbin/start-master.sh
```
Here is an example of Spark log for the above command, which contains a Spark master URL starting with prefix "spark://".

Strt one or more workers and connect them to the master via master-spark-URL.
Go to MasterWebUI, make sure that you have the exact # of workers launched.
```
export MASTER_URL=spark://$(hostname):7077
export SPARK_WORKER_INSTANCES=1
export CORES_PER_WORKER=1 
export TOTAL_CORES=$((${CORES_PER_WORKER}*${SPARK_WORKER_INSTANCES})) 
${SPARK_HOME}/sbin/start-slave.sh -c $CORES_PER_WORKER -m 3G ${MASTER_URL}
```

### 7. Run distributed MNIST training (using feed_dict)

    # hadoop fs -rm -r mnist_model
    ${SPARK_HOME}/bin/spark-submit \
    --master ${MASTER_URL} \
    --conf spark.cores.max=${TOTAL_CORES} \
    --conf spark.task.cpus=${CORES_PER_WORKER} \
    ${TFoS_HOME}/examples/mnist/spark/mnist_spark.py \
    --images mnist/csv/train/images \
    --labels mnist/csv/train/labels \
    --mode train \
    --model mnist_model

### 8. Run distributed MNIST inference (using feed_dict)

    ${SPARK_HOME}/bin/spark-submit \
    --master ${MASTER_URL} \
    --conf spark.cores.max=${TOTAL_CORES} \
    --conf spark.task.cpus=${CORES_PER_WORKER} \
    ${TFoS_HOME}/examples/mnist/spark/mnist_spark.py \
    --images mnist/csv/test/images \
    --labels mnist/csv/test/labels \
    --mode inference \
    --model mnist_model \
    --output predictions

### 10. Shutdown Spark cluster

```
${SPARK_HOME}/sbin/stop-slave.sh
${SPARK_HOME}/sbin/stop-master.sh
```
