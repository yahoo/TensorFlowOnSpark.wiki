## Running TensorFlowOnSpark Locally 

We illustrates how to apply TensorFlowOnSpark in a standalone Spark
cluster, which is installed on your local machine. 

### 1. Clone TensorFlowOnOnSpark code.

```
git clone --recurse-submodules https://github.com/yahoo/TensorFlowOnSpark.git
cd TensorFlowOnSpark
git submodule init
git submodule update --force
git submodule foreach --recursive git clean -dfx

cd TensorFlowOnSpark 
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


### 3. Installing TensorFlow from Binary


Please build and install TensorFlow per [instruction](https://www.tensorflow.org/get_started/os_setup).

On Mac OS, for example, you could install TensorFlow as below:
```
export TF_BINARY_URL=https://storage.googleapis.com/tensorflow/mac/cpu/tensorflow-0.12.1-py2-none-any.whl
sudo pip install --upgrade $TF_BINARY_URL
```

Test TensorFlow:
```
python ${TFoS_HOME}/tensorflow/tensorflow/examples/tutorials/mnist/mnist_with_summaries.py --data_dir ${TFoS_HOME}/mnist
```


### 4. Launch [standalone Spark cluster](http://spark.apache.org/docs/latest/spark-standalone.html)

Start master:
```
${SPARK_HOME}/sbin/start-master.sh
```
Here is an example of Spark log for the above command, which contains a Spark master URL starting with prefix "spark://".

Strt one or more workers and connect them to the master via master-spark-URL.
Go to MasterWebUI, make sure that you have the exact # of workers launched.
```
export MASTER_URL=spark://$(hostname):7077
export SPARK_WORKER_INSTANCES=2
export CORES_PER_WORKER=1 
export TOTAL_CORES=$((${CORES_PER_WORKER}*${SPARK_WORKER_INSTANCES})) 
${SPARK_HOME}/sbin/start-slave.sh -c $CORES_PER_WORKER -m 3G ${MASTER_URL}
```

### 5. Convert the MNIST zip files into HDFS files

```
    ${SPARK_HOME}/bin/spark-submit \
    --master ${MASTER_URL} \
    ${TFoS_HOME}/examples/mnist/mnist_data_setup.py \
    --output user/$USER/mnist/csv \
    --format csv
```

### 6. Run distributed MNIST training (using feed_dict)

```
    # rm -rf mnist_model
    ${SPARK_HOME}/bin/spark-submit \
    --master ${MASTER_URL} \
    --py-files ${TFoS_HOME}/tfspark.zip,${TFoS_HOME}/examples/mnist/spark/mnist_dist.py \
    --conf spark.cores.max=${TOTAL_CORES} \
    --conf spark.task.cpus=${CORES_PER_WORKER} \
    --conf spark.executorEnv.JAVA_HOME="$JAVA_HOME" \
    --conf spark.executorEnv.HADOOP_HDFS_HOME=”$HADOOP_HOME” \
    --conf spark.executorEnv.CLASSPATH=$($HADOOP_HOME/bin/hadoop classpath --glob) \
    ${TFoS_HOME}/examples/mnist/spark/mnist_spark.py \
    --cluster_size ${SPARK_WORKER_INSTANCES} \
    --images user/$USER/mnist/csv/train/images \
    --labels user/$USER/mnist/csv/train/labels \
    --format csv \
    --mode train \
    --model file:/mnist_model
```

### 7. Run distributed MNIST inference (using feed_dict)

```
    # rm -rf predictions
    ${SPARK_HOME}/bin/spark-submit \
    --master ${MASTER_URL} \
    --py-files ${TFoS_HOME}/tfspark.zip,${TFoS_HOME}/examples/mnist/spark/mnist_dist.py \
    --conf spark.cores.max=${TOTAL_CORES} \
    --conf spark.task.cpus=${CORES_PER_WORKER} \
    --conf spark.executorEnv.JAVA_HOME="$JAVA_HOME" \
    --conf spark.executorEnv.HADOOP_HDFS_HOME=”$HADOOP_HOME” \
    --conf spark.executorEnv.CLASSPATH=$($HADOOP_HOME/bin/hadoop classpath --glob) \
    ${TFoS_HOME}/examples/mnist/spark/mnist_spark.py \
    --cluster_size ${SPARK_WORKER_INSTANCES} \
    --images user/$USER/mnist/csv/test/images \
    --labels user/$USER/mnist/csv/test/labels \
    --mode inference \
    --format csv \
    --model file:/mnist_model \
    --output predictions

    ls predictions/part-00000
```

### 8. Shutdown Spark cluster

```
${SPARK_HOME}/sbin/stop-slave.sh
${SPARK_HOME}/sbin/stop-master.sh
```
