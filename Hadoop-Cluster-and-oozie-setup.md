## 1. Download hadoop
   Get the latest copy of hadoop 2.5.X.

## 2. Setup HDFS and YARN

 1) Setup config and format HDFS 

etc/hadoop/hdfs-site.xml
```
<configuration>
     <property>
         <name>dfs.replication</name>
         <value>1</value>
     </property>
</configuration>
```

etc/hadoop/mapred-site.xml
```
<configuration>
        <property>
          <name>mapreduce.framework.name</name>
          <value>yarn</value>
        </property>
	<property>
	  <name>mapred.compress.map.output</name>
	  <value>true</value>
	</property>  
	<property>     
	   <name>mapred.map.output.compression.codec</name>
	   <value>org.apache.hadoop.io.compress.GzipCodec</value>   
	</property> 
	<property>     
	   <name>mapred.output.compression.type</name>        
	   <value>BLOCK</value>
	</property>	
</configuration>
```

etc/hadoop/yarn-site.xml
```
<configuration>
    <property>
        <name>yarn.nodemanager.aux-services</name>
        <value>mapreduce_shuffle</value>
    </property>
    <property>
        <name>yarn.resourcemanager.scheduler.class</name>
        <value>org.apache.hadoop.yarn.server.resourcemanager.scheduler.capacity.CapacityScheduler</value>
    </property>
    <property>
        <name>yarn.nodemanager.resource.memory-mb</name>
        <value>24000</value>
    </property>
    <property>
        <name>yarn.nodemanager.resource.cpu-vcores</name>
        <value>12</value>
    </property>
    <property>
        <name>yarn.log-aggregation-enable</name>
        <value>true</value>
    </property>
</configuration>
```

etc/hadoop/core-site.xml
```
<configuration>
     <property>
         <name>fs.defaultFS</name>
         <value>hdfs://worldwideinside.corp.ne1.yahoo.com:9000</value>
     </property>
     <!-- OOZIE -->
  <property>
    <name>hadoop.proxyuser.srikalyan.hosts</name>
    <value>*</value>
  </property>
  <property>
    <name>hadoop.proxyuser.srikalyan.groups</name>
    <value>*</value>
  </property>
  <property>
    <name>io.compression.codecs</name>
    <value>com.hadoop.compression.lzo.LzoCodec,com.hadoop.compression.lzo.LzopCodec,org.apache.hadoop.io.compress.SnappyCodec</value>
  </property>

  <property>
    <name>io.compression.codec.lzo.class</name>
    <value>com.hadoop.compression.lzo.LzoCodec</value>
  </property>
</configuration>
```
**NOTE**: Instead of Lzo (which is GPL licenced and hence needs to be installed separately) we could use Gzip etc which can be configured as 

```
  <property>
    <name>io.compression.codecs</name>
    <value>org.apache.hadoop.io.compress.GzipCodec,org.apache.hadoop.io.compress.DefaultCodec,org.apache.hadoop.io.compress.BZip2Codec</value>
  </property>

  <property>
    <name>io.compression.codec.lzo.class</name>
    <value>org.apache.hadoop.io.compress.GzipCodec</value>
  </property>
```
However for Lzo / Gzip etc native library support is needed. GzipCodec implementation in java depends on zlib(native). So either you implement your own decompressor and compressor codec which is pure Java based. Read [this](http://hadoop.apache.org/docs/r2.5.2/hadoop-project-dist/hadoop-common/NativeLibraries.html) for more. Native libraries are not supported in Mac/Cygwin(though you can build one). 

```
bin/hdfs namenode -format 
```

 2) Start services 

```
sbin/hadoop-daemon.sh --config etc/hadoop/ --script hdfs start namenode
sbin/hadoop-daemon.sh --config etc/hadoop/ --script hdfs start secondarynamenode
sbin/hadoop-daemon.sh --config etc/hadoop/ --script hdfs start datanode
sbin/yarn-daemon.sh --config etc/hadoop/  start resourcemanager
sbin/yarn-daemon.sh --config etc/hadoop/  start nodemanager
sbin/mr-jobhistory-daemon.sh start historyserver --config etc/hadoop/
```

 3) Stop services 

```
sbin/hadoop-daemon.sh --config etc/hadoop/ --script hdfs stop namenode
sbin/hadoop-daemon.sh --config etc/hadoop/ --script hdfs stop secondarynamenode
sbin/hadoop-daemon.sh --config etc/hadoop/ --script hdfs stop datanode
sbin/yarn-daemon.sh --config etc/hadoop/  stop resourcemanager
sbin/yarn-daemon.sh --config etc/hadoop/  stop nodemanager
sbin/mr-jobhistory-daemon.sh stop historyserver --config etc/hadoop/
```

**++++++++++++++++++++++++++ For Cluster mode +++++++++++++++++++++++++++++++**
**NOTE**: Start and stop only datanode and nodemanager on all the slave nodes.  In a fully distributed cluster add name of the hosts one per line in etc/hadoop/slaves file.
**+++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++++**

 4) Create initial directories

```
hadoop fs -mkdir -p /user/srikalyan/install_base_qa/oozie
hadoop fs -copyFromLocal 3play_hl_cmeta_hourly hdfs://worldwideinside.corp.ne1.yahoo.com:9000/user/srikalyan/install_base_qa/oozie/
```


## 3. Logs
### 3.1 Cluster logs
Following are useful logs

```
HADOOP_HOME/logs/hadoop-srikalyan-namenode-worldwideinside.corp.ne1.yahoo.com.log
HADOOP_HOME/logs/hadoop-srikalyan-datanode-worldwideinside.corp.ne1.yahoo.com.log
HADOOP_HOME/logs/yarn-srikalyan-nodemanager-worldwideinside.corp.ne1.yahoo.com.log
HADOOP_HOME/logs/yarn-srikalyan-resourcemanager-worldwideinside.corp.ne1.yahoo.com.log
```

### 3.2 User application logs
**Ex**: 
```
HADOOP_HOME/logs/userlogs/application_1417157629196_0001/container_1417157629196_0001_01_000001/stdout (and) stderr (and) syslog
```

All the above are application container logs which are bits and pieces (likes task outputs of map/reducer etc). You need to add following to yarn-site.xml
```
yarn.log-aggregation-enable=true
```

to get log aggregation and you could see all the sysout/syslog/syserr logs together.

## 4. Before running any pig jobs.
1) Essential properties

```
export PIG_CLASSPATH=/home/srikalyan/hadoop-2.5.1/etc/hadoop/
export HADOOP_CONF_DIR=/home/srikalyan/hadoop-2.5.1/etc/hadoop/
```


2) Ensure all the hadoop conf xml files are available in the location pointed to by _oozie.libpath_ property in job.properties file.

3) Pass the following to job.properties because default maps and reduces are 2 only!!

```
mapreduce.tasktracker.map.tasks.maximum=20
mapreduce.tasktracker.reduce.tasks.maximum=20
```


4) Make sure the java heap size is appropriately set in workflow.xml which typically passed as parameters override the default mapreduce configuration. This is especially imp when you are running single node cluster and say each map task requires say 4GB and there is no memory available and the job just hangs. These kind of issues can be traced from syslogs.

5) Ensure there are enough virtual memory RAM and v cores configured for the yarn containers viz 

```
yarn.nodemanager.resource.memory-mb
yarn.nodemanager.resource.cpu-vcores
```

  in yarn-site.xml

6) If you are setting output paths to be *.gz etc in your coordinator.xml then the MR job should know the location of the compression libraries and also the compression class name. So add following to core-site.xml

```
io.compression.codecs=org.apache.hadoop.io.compress.GzipCodec,org.apache.hadoop.io.compress.DefaultCodec,org.apache.hadoop.io.compress.BZip2Codec,com.hadoop.compression.lzo.LzoCodec,com.hadoop.compression.lzo.LzopCodec,org.apache.hadoop.io.compress.SnappyCodec,org.apache.hadoop.io.compress.Lz4Codec
io.compression.codec.lzo.class=com.hadoop.compression.lzo.LzoCodec
```


**NOTE**: You need to explicitly install LZO libs because it is GPL licensed and hence not bundled with hadoop.
Download LZO from  http://www.oberhumer.com/opensource/lzo/

```
./configure --enable-shared
make && sudo make install
```
Create hadoop-lzo library as mentioned here (https://github.com/twitter/hadoop-lzo)
		(OR)  use bindings from yahoo dist as follows
- In you Open stack instance install

```
yinst i hadoopippcompression-2.4.1408181859
```


Then check /home/y/share/hadoopippcompression/x86_64 . See this for more.
Get the following 2 files from hadoopcoretree package in dist to HADOOP_HOME/share/hadoop/common/lib and HADOOP_HOME/lib/native respectively

```
  /home/y/share/hadoop-2.4.0.4.1406150551/share/hadoop/common/hadoop-gpl-compression.jar
  /home/y/share/hadoop-2.4.0.4.1406150551/lib/native/Linux-amd64-64/libgplcompression.so
```

Adding entries to the _oozie.libpath_ property effectively means that OOZIE will configure those libraries to be in the mapred.cache.files configuration property (this is a DistributedCache property) when the actions in your workflow are executed. Hadoop will then take care of copying those jars to each cluster node once per job, and the tasks are then configured with the jar in the classpath configuration property mapred.job.classpath.files . But this oozie.libpath is HDFS path.

## 5. Configure capacity scheduler queues (see [here](http://hadoop.apache.org/docs/r2.3.0/hadoop-yarn/hadoop-yarn-site/CapacityScheduler.html))

1) By default there is a **root** queue and it has a child queue called **default** which you can use.
  Refresh queues to see your queue appear there 

```
   yarn rmadmin -refreshQueues
```

  Check the status of queues ACLs as 

```
   mapred queue -showacls
```

## 6. Oozie setup
1) Download oozie  4.0.1 

```
    wget http://apache.tradebit.com/pub/oozie/4.0.1/oozie-4.0.1.tar.gz
```

2) Build with hadoop-2 profile

```
    bin/mkdistro.sh -DskipTests -P hadoop-2 -DjavaVersion=1.7
```
3) Download ExtJS (required for using webconsole)

```
    extjs.com/deploy/ext-2.2.zip
```

4) Create a directory libext.

5) Move ExtJS zip file to libext.

6) cp hadooplibs/hadoop-2/target/oozie-hadoop-2.3.0.oozie-4.0.1.jar libext/

7) cp hadooplibs/hadoop-2/target/hadooplibs/hadooplib-2.3.0.oozie-4.0.1/* libext/

8) The built oozie distribution is available at /home/srikalyan/oozie-4.0.1/distro/target/

9) 
```
   bin/oozie-setup.sh prepare-war
```

10) 
```
   bin/ooziedb.sh create -sqlfile oozie.sql -run
```
11) 
```
   bin/oozied.sh start
```
12) Access webconsole at http://worldwideinside.corp.ne1.yahoo.com:11000/oozie
		See [here](http://oozie.apache.org/docs/4.0.1/DG_QuickStart.html) for more.

13) Add the following to etc/hadoop/core-site.xml and restart hadoop(i.e yarn and dfs)

```
<property>
  <name>hadoop.proxyuser.srikalyan.hosts</name>
  <value>worldwideinside.corp.ne1.yahoo.com</value>
</property>
<property>
  <name>hadoop.proxyuser.srikalyan.groups</name>
  <value>users</value>
</property>
```


14) When running jobs in oozie job.properties must have the following properties mandatory

```
nameNode=HDFS_NN:port
jobTracker=YARN_RM:port (port is 8032 by default)
queueName=default
oozie.wf.application.path=${nameNode}/user/${user.name}/${examplesRoot}/map-reduce
outputDir=map-reduce
```

**NOTE :** One of the below 3 is needed to launch workflow(or) coordinator(or) bundle respectively. 

```
oozie.wf.application.path
oozie.coord.application.path
oozie.bundle.application.path
```

Add to conf/oozie-site.xml

```
    <property>
        <name>oozie.service.ProxyUserService.proxyuser.srikalyan.hosts</name>
        <value>*</value>
    </property>
    <property>
        <name>oozie.service.ProxyUserService.proxyuser.srikalyan.groups</name>
        <value>*</value>
    </property>
```

15) Run a job

```
oozie-4.0.1/bin/oozie job -oozie http://worldwideinside.corp.ne1.yahoo.com:11000/oozie  -auth SIMPLE -config 3play_hl_cmeta_hourly/bin/job.properties -run
```


16) Kill a job

```
oozie-4.0.1/bin/oozie job -oozie http://worldwideinside.corp.ne1.yahoo.com:11000/oozie -auth SIMPLE -kill 0000006-141127060600955-oozie-srik-C
```


## 7. Other resources 
1) http://gauravkohli.com/2014/08/26/apache-oozie-installation-on-hadoop-2-4-1/

2) http://hadoop.apache.org/docs/r2.5.1/hadoop-project-dist/hadoop-common/ClusterSetup.html
