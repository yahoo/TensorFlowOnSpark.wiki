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
rm hadoop-2.6.4.tar
export HADOOP_HOME=$(pwd)/hadoop-2.6.4
export PATH=${HADOOP_HOME}/bin:${PATH}
${TFoS_HOME}/scripts/local-setup-spark.sh
rm spark-1.6.0-bin-hadoop2.6.tar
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
export MASTER=spark://$(hostname):7077
export SPARK_WORKER_INSTANCES=2
export CORES_PER_WORKER=1 
export TOTAL_CORES=$((${CORES_PER_WORKER}*${SPARK_WORKER_INSTANCES})) 
${SPARK_HOME}/sbin/start-slave.sh -c $CORES_PER_WORKER -m 3G ${MASTER}
```

### 5. Convert the MNIST zip files 

```
    rm -rf examples/mnist/csv
    ${SPARK_HOME}/bin/spark-submit \
    --master ${MASTER} \
    ${TFoS_HOME}/examples/mnist/mnist_data_setup.py \
    --output examples/mnist/csv \
    --format csv
    ls examples/mnist/csv/*/*
```

### 6. Run distributed MNIST training (using feed_dict)

```
    # rm -rf mnist_model
    ${SPARK_HOME}/bin/spark-submit \
    --master ${MASTER} \
    --py-files ${TFoS_HOME}/tfspark.zip,${TFoS_HOME}/examples/mnist/spark/mnist_dist.py \
    --conf spark.cores.max=${TOTAL_CORES} \
    --conf spark.task.cpus=${CORES_PER_WORKER} \
    --conf spark.executorEnv.JAVA_HOME="$JAVA_HOME" \
    --conf spark.executorEnv.HADOOP_HDFS_HOME=”$HADOOP_HOME” \
    --conf spark.executorEnv.CLASSPATH=$($HADOOP_HOME/bin/hadoop classpath --glob) \
    ${TFoS_HOME}/examples/mnist/spark/mnist_spark.py \
    --cluster_size ${SPARK_WORKER_INSTANCES} \
    --images examples/mnist/csv/train/images \
    --labels examples/mnist/csv/train/labels \
    --format csv \
    --mode train \
    --model mnist_model

    ls -l mnist_model
```

### 7. Run distributed MNIST inference (using feed_dict)

```
    # rm -rf predictions
    ${SPARK_HOME}/bin/spark-submit \
    --master ${MASTER} \
    --py-files ${TFoS_HOME}/tfspark.zip,${TFoS_HOME}/examples/mnist/spark/mnist_dist.py \
    --conf spark.cores.max=${TOTAL_CORES} \
    --conf spark.task.cpus=${CORES_PER_WORKER} \
    --conf spark.executorEnv.JAVA_HOME="$JAVA_HOME" \
    --conf spark.executorEnv.HADOOP_HDFS_HOME=”$HADOOP_HOME” \
    --conf spark.executorEnv.CLASSPATH=$($HADOOP_HOME/bin/hadoop classpath --glob) \
    ${TFoS_HOME}/examples/mnist/spark/mnist_spark.py \
    --cluster_size ${SPARK_WORKER_INSTANCES} \
    --images examples/mnist/csv/test/images \
    --labels examples/mnist/csv/test/labels \
    --mode inference \
    --format csv \
    --model mnist_model \
    --output predictions

    less predictions/part-00000
```

The prediction result should look like:
```
2017-02-08T15:12:44.181351 Label: [ 0.  0.  1.  0.  0.  0.  0.  0.  0.  0.], Prediction: 2
2017-02-08T15:12:44.181823 Label: [ 0.  1.  0.  0.  0.  0.  0.  0.  0.  0.], Prediction: 1
2017-02-08T15:12:44.182224 Label: [ 1.  0.  0.  0.  0.  0.  0.  0.  0.  0.], Prediction: 0
2017-02-08T15:12:44.182638 Label: [ 0.  0.  0.  0.  1.  0.  0.  0.  0.  0.], Prediction: 4
2017-02-08T15:12:44.183080 Label: [ 0.  1.  0.  0.  0.  0.  0.  0.  0.  0.], Prediction: 1
2017-02-08T15:12:44.183515 Label: [ 0.  0.  0.  0.  1.  0.  0.  0.  0.  0.], Prediction: 4
2017-02-08T15:12:44.183946 Label: [ 0.  0.  0.  0.  0.  0.  0.  0.  0.  1.], Prediction: 9
2017-02-08T15:12:44.184381 Label: [ 0.  0.  0.  0.  0.  1.  0.  0.  0.  0.], Prediction: 6
2017-02-08T15:12:44.184818 Label: [ 0.  0.  0.  0.  0.  0.  0.  0.  0.  1.], Prediction: 9
2017-02-08T15:12:44.185254 Label: [ 1.  0.  0.  0.  0.  0.  0.  0.  0.  0.], Prediction: 0
2017-02-08T15:12:44.185690 Label: [ 0.  0.  0.  0.  0.  0.  1.  0.  0.  0.], Prediction: 6
2017-02-08T15:12:44.186080 Label: [ 0.  0.  0.  0.  0.  0.  0.  0.  0.  1.], Prediction: 9
2017-02-08T15:12:44.186472 Label: [ 1.  0.  0.  0.  0.  0.  0.  0.  0.  0.], Prediction: 0
2017-02-08T15:12:44.186863 Label: [ 0.  1.  0.  0.  0.  0.  0.  0.  0.  0.], Prediction: 1
2017-02-08T15:12:44.187311 Label: [ 0.  0.  0.  0.  0.  1.  0.  0.  0.  0.], Prediction: 5
```

### 7. Interactive Learning with IPython Notebook

Install additional software required by IPython Notebooks.
```
sudo pip install ipython ipython[notebook] 
```

Launch IPython notebook on Master node.
```
pushd ${TFoS_HOME}/examples/mnist
export IPYTHON_OPTS="notebook --no-browser --ip=`hostname`"
IPYTHON=1 pyspark  --master ${MASTER} \
--conf spark.cores.max=${TOTAL_CORES} \
--conf spark.task.cpus=${CORES_PER_WORKER} \
--py-files ${TFoS_HOME}/tfspark.zip,${TFoS_HOME}/examples/mnist/spark/mnist_dist.py \
--conf spark.executorEnv.JAVA_HOME="$JAVA_HOME" \
--conf spark.executorEnv.HADOOP_HDFS_HOME=”$HADOOP_HOME”
```

Launch a browser to access notebook via the following URL:
```
http://localhost:8888/notebooks/TFOS_spark_demo.ipynb
```
### 8. Shutdown Spark cluster

```
${SPARK_HOME}/sbin/stop-slave.sh
${SPARK_HOME}/sbin/stop-master.sh
```
